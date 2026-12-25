local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local VirtualInputManager = nil
pcall(function() VirtualInputManager = game:GetService("VirtualInputManager") end)

local lp = Players.LocalPlayer
local PlayerGui = lp:WaitForChild("PlayerGui")

-- stop a previous run of this script before starting a new one
local env = (typeof(getgenv) == "function" and getgenv()) or _G
if env.NaneskShutdown then pcall(env.NaneskShutdown) end

local GUI_NAME = "NaneskLootPanelV5"
local old = PlayerGui:FindFirstChild(GUI_NAME)
if old then old:Destroy() end

local CONFIG = {
	LogoImage = "", -- optional: "rbxassetid://123456" to use your own logo
	FilterMode = "ALL", -- "ALL" or "WHITELIST"
	OnlyItems = { "GoldBar", "Statue", "Trophy", "Briefcase", "Laptop", "CashBox", "Typewriter", "MusicBox", "GoldenFireExtinguisher", "DeskPhone", "Medkit" },
	ItemsPerTrip = 6,
	HeightOffset = 2.5,
	LiftIgnoreRadius = 14,
	DropRadius = 8, -- only drop when this close to the lift spot
	TpWait = 0.2, -- raise to 0.3 if pickups are missed
	PickupDelay = 0.2,
	DropWait = 0.12, -- raise to 0.18 if items are left in slots
	DropRounds = 4, -- max rounds when the hotbar can be read
	BlindRounds = 2, -- rounds when the hotbar cannot be read
	StuckSeconds = 20,
	EmptyBeforeNextFloor = 5,
	ScanInterval = 5,
	ScanYieldEvery = 2000,
	DropKey = Enum.KeyCode.Q,
	FailCooldown = 4,
	TakenCooldown = 30,
	MaxCycles = 5000,
}

local BLOCKED_WORDS = {
	"hide", "closet", "locker", "cabinet", "wardrobe", "vent", "hiding",
	"exit", "leave", "door", "lift", "elevator", "button", "switch", "shop", "call",
	"go down", "going down", "lucky", "jumpscare",
}
local BUTTON_WORDS = { "button", "floor", "start", "lever", "panel", "next" }
local SHOP_ITEMS = { "EXTRA LIFE", "3 FLARES", "POLAROID" }
local SLOT_KEYS = {
	Enum.KeyCode.One, Enum.KeyCode.Two, Enum.KeyCode.Three,
	Enum.KeyCode.Four, Enum.KeyCode.Five, Enum.KeyCode.Six,
}

local state = {
	loot = false,
	drop = false,
	alive = true,
	busy = false,
	run = 0,
	liftCF = nil,
	liftPause = 0,
	pauseDropped = false,
	lastProgress = 0,
	canReadSlots = false,
	cooldown = {},
	fails = {},
	shopPick = {},
	cache = {},
	lastScan = 0,
}

local whitelist = {}
for _, name in ipairs(CONFIG.OnlyItems) do
	whitelist[string.lower(name)] = true
end

local connections = {}
local statusLabel

----------------------------------------------------------------
-- helpers
----------------------------------------------------------------
local function setStatus(txt)
	if statusLabel and state.alive then
		statusLabel.Text = tostring(txt)
	end
end

local function plainText(gui)
	return string.upper((gui.Text:gsub("<.->", "")))
end

local function isOurs(gui)
	local panel = PlayerGui:FindFirstChild(GUI_NAME)
	return panel ~= nil and gui:IsDescendantOf(panel)
end

-- a GUI only counts as shown if every parent is shown too
local function isShown(gui)
	local cur = gui
	while cur and cur ~= PlayerGui do
		if cur:IsA("GuiObject") and not cur.Visible then return false end
		if cur:IsA("LayerCollector") and not cur.Enabled then return false end
		cur = cur.Parent
	end
	return true
end

local function containsBlockedWord(str)
	local s = string.lower(str or "")
	for _, w in ipairs(BLOCKED_WORDS) do
		if s:find(w, 1, true) then return true end
	end
	return false
end

local function getHRP()
	local char = lp.Character
	return char and char:FindFirstChild("HumanoidRootPart")
end

local function teleportSafe(cf)
	local ok = pcall(function()
		local char = lp.Character
		local hum = char and char:FindFirstChildOfClass("Humanoid")
		local hrp = char and char:FindFirstChild("HumanoidRootPart")
		if not hrp or not cf then return end
		if hum and hum.Sit then hum.Sit = false end
		hrp.AssemblyLinearVelocity = Vector3.zero
		hrp.AssemblyAngularVelocity = Vector3.zero
		char:PivotTo(cf)
	end)
	return ok and getHRP() ~= nil
end

local function getPromptPart(prompt, model)
	local p = prompt.Parent
	if p and p:IsA("Attachment") then p = p.Parent end
	if p and p:IsA("BasePart") then return p end
	return model and (model.PrimaryPart or model:FindFirstChildWhichIsA("BasePart", true))
end

local function firePrompt(prompt)
	if typeof(fireproximityprompt) == "function" then
		pcall(fireproximityprompt, prompt)
	else
		pcall(function()
			prompt:InputHoldBegin()
			task.wait(0.1)
			prompt:InputHoldEnd()
		end)
	end
end

local function pressKey(key)
	if not VirtualInputManager then return end
	pcall(function()
		VirtualInputManager:SendKeyEvent(true, key, false, game)
		task.wait(0.03)
		VirtualInputManager:SendKeyEvent(false, key, false, game)
	end)
end

local function getFloor()
	for _, gui in ipairs(PlayerGui:GetDescendants()) do
		if gui:IsA("TextLabel") then
			local n = plainText(gui):match("FLOOR%s*(%d+)%s*/")
			if n and isShown(gui) then return tonumber(n) end
		end
	end
	return nil
end

----------------------------------------------------------------
-- lift position (found automatically)
----------------------------------------------------------------
local function findLiftFloor()
	local map = workspace:FindFirstChild("Map")
	local lift = map and map:FindFirstChild("Lift")
	local floorPart = lift and lift:FindFirstChild("Floor")
	if floorPart and floorPart:IsA("BasePart") then return floorPart end
	return nil
end

local function isOver(part, pos)
	local p = part.CFrame:PointToObjectSpace(pos)
	return math.abs(p.X) <= part.Size.X / 2 and math.abs(p.Z) <= part.Size.Z / 2
end

local function floorCentre(part)
	return CFrame.new(part.Position + Vector3.new(0, part.Size.Y / 2 + 3, 0))
end

local function setLiftSpot()
	local floorPart = findLiftFloor()
	local hrp = getHRP()
	if floorPart then
		if hrp and isOver(floorPart, hrp.Position) and math.abs(hrp.Position.Y - floorPart.Position.Y) < 12 then
			state.liftCF = hrp.CFrame
		else
			state.liftCF = floorCentre(floorPart)
		end
		return "LIFT FOUND"
	end
	if hrp then
		state.liftCF = hrp.CFrame
		return "LIFT = YOUR SPOT"
	end
	return nil
end

local function atLift()
	local hrp = getHRP()
	if not hrp or not state.liftCF then return false end
	local d = hrp.Position - state.liftCF.Position
	-- piles of loot can push the character up, so height is checked loosely
	return Vector2.new(d.X, d.Z).Magnitude <= CONFIG.DropRadius and math.abs(d.Y) <= 15
end

local function returnToLift()
	if not state.liftCF then return false end
	for _ = 1, 3 do
		teleportSafe(state.liftCF)
		task.wait(0.2)
		if atLift() then return true end
	end
	return false
end

----------------------------------------------------------------
-- touch controls
----------------------------------------------------------------
-- switch Roblox back to touch controls (thumbstick and jump button)
local function restoreTouch()
	if not UserInputService.TouchEnabled then return end
	pcall(function() game:GetService("GuiService").TouchControlsEnabled = true end)
	local prompts = game:GetService("ProximityPromptService")
	pcall(function() prompts.Enabled = false end) -- so the fake tap cannot hit a prompt
	pcall(function()
		local size = workspace.CurrentCamera.ViewportSize
		VirtualInputManager:SendTouchEvent(99, 0, size.X * 0.25, size.Y * 0.3)
		task.wait(0.03)
		VirtualInputManager:SendTouchEvent(99, 2, size.X * 0.25, size.Y * 0.3)
		task.wait(0.05)
	end)
	pcall(function() prompts.Enabled = true end)
	pcall(function()
		local controls = require(lp.PlayerScripts:WaitForChild("PlayerModule", 2)):GetControls()
		pcall(function()
			local touchModule = controls:SelectTouchModule()
			if touchModule then controls:SwitchToController(touchModule) end
		end)
		controls:Disable()
		controls:Enable()
	end)
	pcall(function()
		local touchGui = PlayerGui:FindFirstChild("TouchGui")
		touchGui.Enabled = true
		touchGui.TouchControlFrame.Visible = true
	end)
end

local function restoreAfterStop()
	task.delay(0.6, restoreTouch)
	task.delay(2, restoreTouch)
end

----------------------------------------------------------------
-- game buttons and hotbar
----------------------------------------------------------------
local function findGameButtons(match)
	local list = {}
	for _, gui in ipairs(PlayerGui:GetDescendants()) do
		if gui:IsA("GuiButton") and not isOurs(gui) then
			local txt = gui:IsA("TextButton") and string.upper(gui.Text) or ""
			if match(txt, string.upper(gui.Name)) and isShown(gui) then
				table.insert(list, gui)
			end
		end
	end
	return list
end

local function clickButtons(list)
	if typeof(firesignal) ~= "function" then return end
	for _, b in ipairs(list) do
		pcall(firesignal, b.MouseButton1Click)
		pcall(firesignal, b.Activated)
	end
end

local function clickExitIfHiding()
	local list = findGameButtons(function(txt, nm)
		return txt:find("EXIT", 1, true) ~= nil or nm:find("EXIT", 1, true) ~= nil
	end)
	if #list == 0 or typeof(firesignal) ~= "function" then return false end
	clickButtons(list)
	pressKey(Enum.KeyCode.E)
	task.wait(0.2)
	return true
end

-- find the 6 hotbar slots by their number labels
local function findHotbar()
	local slots = {}
	for _, gui in ipairs(PlayerGui:GetDescendants()) do
		if (gui:IsA("TextLabel") or gui:IsA("TextButton")) and not isOurs(gui) then
			local n = tonumber(gui.Text)
			local slot = gui.Parent
			if n and n % 1 == 0 and n >= 1 and n <= 6 and slot and slot:IsA("GuiObject") and isShown(gui) then
				local score = gui.AbsolutePosition.X + gui.AbsolutePosition.Y
				-- the top-left number is the slot number (others are stack counts)
				if not slots[slot] or score < slots[slot].score then
					slots[slot] = { n = n, score = score }
				end
			end
		end
	end
	local bars = {}
	for slot, info in pairs(slots) do
		local bar = slot.Parent
		bars[bar] = bars[bar] or {}
		bars[bar][info.n] = slot
	end
	for _, bar in pairs(bars) do
		if bar[1] and bar[2] and bar[3] and bar[4] and bar[5] and bar[6] then return bar end
	end
	return nil
end

-- list of filled slot numbers, or nil if the hotbar cannot be read
local function filledSlots()
	local bar = findHotbar()
	if not bar then return nil end
	local list = {}
	for i = 1, 6 do
		for _, d in ipairs(bar[i]:GetDescendants()) do
			if d:IsA("ViewportFrame") and isShown(d) and d:FindFirstChildWhichIsA("BasePart", true) then
				table.insert(list, i)
				break
			end
		end
	end
	if #list > 0 then state.canReadSlots = true end
	if not state.canReadSlots then return nil end
	return list
end

local function dropHeld(buttons)
	clickButtons(buttons)
	pressKey(CONFIG.DropKey)
	task.wait(CONFIG.DropWait)
end

local function dropAllSlots(keepGoing)
	-- never drop outside the lift
	local function canDrop()
		if not state.alive or not keepGoing() then return false end
		if atLift() then return true end
		local hrp = getHRP()
		-- pushed a little by the loot pile: step back in
		if hrp and state.liftCF and (hrp.Position - state.liftCF.Position).Magnitude < 25 then
			return returnToLift()
		end
		return false
	end
	if not canDrop() then return end

	local buttons = findGameButtons(function(txt, nm) return txt == "DROP" or nm == "DROP" end)
	local pressed = false

	for round = 1, CONFIG.DropRounds do
		local filled = filledSlots()
		if filled and #filled == 0 then break end
		if not filled and round > CONFIG.BlindRounds then break end
		if not canDrop() then break end

		setStatus("DROPPING (round " .. round .. ")")
		state.lastProgress = os.clock()
		pressed = true
		dropHeld(buttons)
		for _, i in ipairs(filled or { 1, 2, 3, 4, 5, 6 }) do
			if not canDrop() then break end
			pressKey(SLOT_KEYS[i])
			task.wait(CONFIG.DropWait)
			if not canDrop() then break end
			dropHeld(buttons)
		end
		if filled then task.wait(0.15) end -- let the hotbar update
	end

	if pressed then task.spawn(restoreTouch) end
end

local function isFull()
	for _, gui in ipairs(PlayerGui:GetDescendants()) do
		if gui:IsA("TextLabel") and gui.TextTransparency < 0.9 and not isOurs(gui) then
			local t = plainText(gui)
			if (t:find("BACKPACK FULL", 1, true) or t:find("HANDS ARE FULL", 1, true)) and isShown(gui) then
				return true
			end
		end
	end
	return false
end

----------------------------------------------------------------
-- looting
----------------------------------------------------------------
local function isAllowedItem(name)
	if CONFIG.FilterMode ~= "WHITELIST" then return true end
	return whitelist[string.lower(name or "")] == true
end

local function isHidingOrNonLoot(model, prompt)
	if containsBlockedWord(prompt.Name) or containsBlockedWord(prompt.ActionText) or containsBlockedWord(prompt.ObjectText) then
		return true
	end
	local cur = model
	for _ = 1, 5 do
		if not cur or cur == workspace then break end
		if containsBlockedWord(cur.Name) or cur:FindFirstChildOfClass("Humanoid") then return true end
		cur = cur.Parent
	end
	return false
end

local function isInsideLift(model, part)
	local map = workspace:FindFirstChild("Map")
	local lift = map and map:FindFirstChild("Lift")
	if lift and model and model:IsDescendantOf(lift) then return true end
	if state.liftCF and part then
		local d = part.Position - state.liftCF.Position
		if Vector2.new(d.X, d.Z).Magnitude <= CONFIG.LiftIgnoreRadius then return true end
	end
	return false
end

local function scanItems()
	setStatus("SCANNING...")
	local list = {}
	local count = 0
	for _, obj in ipairs(workspace:GetDescendants()) do
		count += 1
		if count % CONFIG.ScanYieldEvery == 0 then
			task.wait()
			if not state.alive then return list end
		end
		if not obj:IsA("ProximityPrompt") or not obj.Enabled then continue end

		local model = obj:FindFirstAncestorOfClass("Model")
		if isHidingOrNonLoot(model, obj) then continue end
		if model and not isAllowedItem(model.Name) then continue end

		local part = getPromptPart(obj, model)
		if part and not isInsideLift(model, part) then
			table.insert(list, { model = model, part = part, prompt = obj })
		end
	end
	state.cache = list
	state.lastScan = os.clock()
	setStatus("FOUND: " .. #list)
	return list
end

local function findRandomItem()
	local list = state.cache
	if #list == 0 or (os.clock() - state.lastScan) >= CONFIG.ScanInterval then
		list = scanItems()
	end

	local now = os.clock()
	local valid = {}
	for _, item in ipairs(list) do
		local prompt, part = item.prompt, item.part
		if prompt:IsDescendantOf(workspace) and prompt.Enabled and part.Parent
			and not isInsideLift(item.model, part) then
			local cd = state.cooldown[prompt]
			if not cd or cd <= now then table.insert(valid, item) end
		end
	end
	if #valid == 0 then return nil end
	return valid[math.random(1, #valid)]
end

local function isTaken(prompt)
	if not prompt:IsDescendantOf(workspace) or not prompt.Enabled then return true end
	return lp.Character ~= nil and prompt:IsDescendantOf(lp.Character)
end

local function grabItem(item, countFail)
	if os.clock() < state.liftPause then return false end
	state.lastProgress = os.clock()
	local prompt, part = item.prompt, item.part
	setStatus("LOOT: " .. (item.model and item.model.Name or part.Name))
	-- use position only, so a rotated item cannot flip the character
	if not teleportSafe(CFrame.new(part.Position + Vector3.new(0, CONFIG.HeightOffset, 0))) then
		return false
	end
	task.wait(CONFIG.TpWait)
	pcall(function()
		prompt.HoldDuration = 0
		prompt.RequiresLineOfSight = false
	end)
	for _ = 1, 3 do
		if isTaken(prompt) then break end
		firePrompt(prompt)
		local deadline = os.clock() + CONFIG.PickupDelay
		repeat task.wait() until isTaken(prompt) or os.clock() >= deadline
	end
	local taken = isTaken(prompt)
	state.cooldown[prompt] = os.clock() + (taken and CONFIG.TakenCooldown or CONFIG.FailCooldown)
	if not taken and (countFail or not isFull()) then
		state.fails[prompt] = (state.fails[prompt] or 0) + 1
		if state.fails[prompt] >= 3 then -- skip for 45 seconds, then retry
			state.cooldown[prompt] = os.clock() + 45
			state.fails[prompt] = 0
		end
	end
	return taken
end

----------------------------------------------------------------
-- next floor
----------------------------------------------------------------
local function findGoDown()
	local found = {}
	for _, obj in ipairs(workspace:GetDescendants()) do
		if obj:IsA("ProximityPrompt") and obj.Enabled then
			local text = string.lower(obj.ActionText .. " " .. obj.ObjectText .. " " .. obj.Name)
			if text:find("go down", 1, true) or text:find("godown", 1, true) then
				local part = getPromptPart(obj, obj:FindFirstAncestorOfClass("Model"))
				if part then table.insert(found, { obj = obj, part = part }) end
			end
		end
	end
	return found
end

-- backup if the prompt has no "Go Down" text: buttons close to the lift
local function findLiftButtons()
	local found = {}
	if not state.liftCF then return found end
	for _, obj in ipairs(workspace:GetDescendants()) do
		local isPrompt = obj:IsA("ProximityPrompt") and obj.Enabled
		if isPrompt or obj:IsA("ClickDetector") then
			local model = obj:FindFirstAncestorOfClass("Model")
			local part = getPromptPart(obj, model)
			if part and (part.Position - state.liftCF.Position).Magnitude <= 25 then
				local text = obj.Name .. " " .. obj.Parent.Name .. " " .. (model and model.Name or "")
				if isPrompt then text ..= " " .. obj.ActionText .. " " .. obj.ObjectText end
				text = string.lower(text)
				if not text:find("lucky", 1, true) and not text:find("jumpscare", 1, true) then
					for _, w in ipairs(BUTTON_WORDS) do
						if text:find(w, 1, true) then
							table.insert(found, { obj = obj, part = part })
							break
						end
					end
				end
			end
		end
	end
	return found
end

-- true only while a countdown is really ticking
local countSeen = setmetatable({}, { __mode = "k" })
local function isGoingDown()
	local map = workspace:FindFirstChild("Map")
	local live = false
	for _, root in ipairs({ PlayerGui, map and map:FindFirstChild("Lift") }) do
		for _, gui in ipairs(root:GetDescendants()) do
			if gui:IsA("TextLabel") and gui.TextTransparency < 0.9 and not isOurs(gui) then
				local t = plainText(gui)
				if t:find("GET IN THE LIFT", 1, true) or t:find("GOING DOWN IN", 1, true) then
					local m, sec = t:match("(%d+):(%d%d)")
					if m and tonumber(m) * 60 + tonumber(sec) > 0 and isShown(gui) then
						local rec = countSeen[gui]
						if not rec then
							rec = { text = t, at = os.clock() }
							countSeen[gui] = rec
						elseif rec.text ~= t then
							rec.text, rec.at = t, os.clock()
						end
						if os.clock() - rec.at < 2.5 then live = true end
					end
				end
			end
		end
	end
	return live
end

local function goNextFloor(running)
	local oldFloor = getFloor()
	local list = findGoDown()
	if #list == 0 then list = findLiftButtons() end
	if #list == 0 then
		setStatus("NO GO DOWN BUTTON FOUND")
		return false
	end
	for i = 1, math.min(#list, 3) do
		if not running() then return false end
		local c = list[i]
		setStatus("PRESSING GO DOWN")
		teleportSafe(CFrame.new(c.part.Position + Vector3.new(0, CONFIG.HeightOffset, 0)))
		task.wait(0.4)
		if not running() then return false end
		if c.obj:IsA("ClickDetector") then
			if typeof(fireclickdetector) == "function" then pcall(fireclickdetector, c.obj) end
		else
			pcall(function()
				c.obj.HoldDuration = 0
				c.obj.RequiresLineOfSight = false
			end)
			firePrompt(c.obj)
		end
		task.wait(0.3)
		if not running() then return false end
		returnToLift()
		setStatus("WAITING FOR NEXT FLOOR")

		local pressedAt, counting = os.clock(), false
		state.lastProgress = pressedAt
		while running() and os.clock() < pressedAt + 90 do
			task.wait(0.5)
			if running() and not atLift() then teleportSafe(state.liftCF) end
			if isGoingDown() then
				counting = true
				state.lastProgress = os.clock()
			end
			local now = getFloor()
			if now and oldFloor and now ~= oldFloor then
				task.wait(4)
				if running() then returnToLift() end
				return true
			end
			if not counting and os.clock() - pressedAt > 6 then break end
		end
		if counting and not oldFloor then return true end
	end
	setStatus("COULD NOT GO DOWN")
	return false
end

----------------------------------------------------------------
-- shop
----------------------------------------------------------------
-- the price button on the same card as the item name
local function findBuyButton(itemName)
	for _, gui in ipairs(PlayerGui:GetDescendants()) do
		if gui:IsA("TextLabel") and not isOurs(gui) and plainText(gui):match("^%s*(.-)%s*$") == itemName then
			local node = gui.Parent
			for _ = 1, 3 do
				if not node or node == PlayerGui then break end
				local buttons = {}
				if node:IsA("GuiButton") then table.insert(buttons, node) end
				for _, d in ipairs(node:GetDescendants()) do
					if d:IsA("GuiButton") then table.insert(buttons, d) end
				end
				if #buttons == 1 then return buttons[1] end
				if #buttons > 1 then break end -- not sure which item: do not click
				node = node.Parent
			end
		end
	end
	return nil
end

local function buySelected()
	for _, itemName in ipairs(SHOP_ITEMS) do
		if not state.alive then return end
		if state.shopPick[itemName] then
			local b = findBuyButton(itemName)
			if b and typeof(firesignal) == "function" then
				-- fire one signal only, so it is not bought twice
				local useActivated = typeof(getconnections) == "function" and #getconnections(b.Activated) > 0
				pcall(firesignal, useActivated and b.Activated or b.MouseButton1Click)
				setStatus("BUY CLICKED: " .. itemName)
			else
				setStatus("OPEN THE SHOP ONCE: " .. itemName)
			end
			task.wait(0.5)
		end
	end
end

----------------------------------------------------------------
-- menu
----------------------------------------------------------------
local OFF_COLOR = Color3.fromRGB(35, 42, 58)
local ON_COLOR = Color3.fromRGB(22, 135, 82)
local BG_COLOR = Color3.fromRGB(18, 22, 30)

local sg = Instance.new("ScreenGui")
sg.Name = GUI_NAME
sg.ResetOnSpawn = false
sg.DisplayOrder = 999
sg.Parent = PlayerGui

local function makePanel(parent, width, height, position)
	local f = Instance.new("Frame")
	f.Size = UDim2.new(0, width, 0, height)
	f.Position = position
	f.BackgroundColor3 = BG_COLOR
	f.BorderSizePixel = 0
	f.Active = true
	f.Parent = parent
	return f
end

local function makeLabel(parent, text, color)
	local l = Instance.new("TextLabel")
	l.Size = UDim2.new(1, -16, 0, 20)
	l.Position = UDim2.new(0, 8, 0, 4)
	l.BackgroundTransparency = 1
	l.TextColor3 = color
	l.Font = Enum.Font.GothamBold
	l.TextSize = 11
	l.TextTruncate = Enum.TextTruncate.AtEnd
	l.Text = text
	l.Parent = parent
	return l
end

local function makeBtn(parent, text, y, color)
	local b = Instance.new("TextButton")
	b.Size = UDim2.new(1, -16, 0, 28)
	b.Position = UDim2.new(0, 8, 0, y)
	b.BackgroundColor3 = color
	b.TextColor3 = Color3.new(1, 1, 1)
	b.Font = Enum.Font.GothamBold
	b.TextSize = 12
	b.Text = text
	b.Parent = parent
	return b
end

local frame = makePanel(sg, 200, 158, UDim2.new(1, -216, 0, 40))
statusLabel = makeLabel(frame, "IDLE", Color3.fromRGB(140, 220, 255))
local lootBtn = makeBtn(frame, "AUTO LOOT: OFF", 28, OFF_COLOR)
local dropBtn = makeBtn(frame, "AUTO DROP: OFF", 60, OFF_COLOR)
local shopBtn = makeBtn(frame, "JEREMY'S SHOP", 92, Color3.fromRGB(150, 110, 30))
local destroyBtn = makeBtn(frame, "DESTROY GUI", 124, Color3.fromRGB(165, 32, 42))

local shopFrame = makePanel(frame, 160, 154, UDim2.new(0, -166, 0, 0))
shopFrame.Visible = false
makeLabel(shopFrame, "AUTO BUY EACH FLOOR", Color3.fromRGB(255, 210, 90))
for i, itemName in ipairs(SHOP_ITEMS) do
	local b = makeBtn(shopFrame, itemName .. ": OFF", 26 + (i - 1) * 32, OFF_COLOR)
	b.MouseButton1Click:Connect(function()
		state.shopPick[itemName] = not state.shopPick[itemName]
		b.Text = itemName .. (state.shopPick[itemName] and ": ON" or ": OFF")
		b.BackgroundColor3 = state.shopPick[itemName] and ON_COLOR or OFF_COLOR
	end)
end
makeBtn(shopFrame, "BUY NOW", 122, Color3.fromRGB(150, 110, 30)).MouseButton1Click:Connect(function()
	task.spawn(buySelected)
end)
shopBtn.MouseButton1Click:Connect(function()
	shopFrame.Visible = not shopFrame.Visible
end)

-- round logo button: tap to open/close, drag to move
local logo = Instance.new("TextButton")
logo.Size = UDim2.new(0, 44, 0, 44)
logo.Position = UDim2.new(0, 10, 0, 4)
logo.BackgroundColor3 = BG_COLOR
logo.TextColor3 = Color3.fromRGB(140, 220, 255)
logo.Font = Enum.Font.GothamBlack
logo.TextSize = 22
logo.Text = CONFIG.LogoImage == "" and "N" or ""
logo.AutoButtonColor = false
logo.Parent = sg
local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(1, 0)
corner.Parent = logo
local stroke = Instance.new("UIStroke")
stroke.Color = Color3.fromRGB(140, 220, 255)
stroke.Thickness = 2
stroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
stroke.Parent = logo
if CONFIG.LogoImage ~= "" then
	local image = Instance.new("ImageLabel")
	image.Size = UDim2.new(1, 0, 1, 0)
	image.BackgroundTransparency = 1
	image.Image = CONFIG.LogoImage
	image.Parent = logo
	local imageCorner = corner:Clone()
	imageCorner.Parent = image
end

local function makeDraggable(obj, onTap)
	local active, dragStart, startPos, moved
	table.insert(connections, obj.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
			active, dragStart, startPos, moved = input, input.Position, obj.Position, false
		end
	end))
	table.insert(connections, UserInputService.InputChanged:Connect(function(input)
		if active and (input == active or input.UserInputType == Enum.UserInputType.MouseMovement) then
			local d = input.Position - dragStart
			if d.Magnitude > 8 then moved = true end
			if moved then
				obj.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X, startPos.Y.Scale, startPos.Y.Offset + d.Y)
			end
		end
	end))
	table.insert(connections, UserInputService.InputEnded:Connect(function(input)
		if active and (input == active or input.UserInputType == Enum.UserInputType.MouseButton1) then
			active = nil
			if not moved and onTap then onTap() end
		end
	end))
end

makeDraggable(logo, function() frame.Visible = not frame.Visible end)
makeDraggable(frame)

----------------------------------------------------------------
-- main logic
----------------------------------------------------------------
local function refreshUI()
	if not state.alive then return end
	lootBtn.Text = state.loot and "AUTO LOOT: ON" or "AUTO LOOT: OFF"
	lootBtn.BackgroundColor3 = state.loot and ON_COLOR or OFF_COLOR
	dropBtn.Text = state.drop and "AUTO DROP: ON" or "AUTO DROP: OFF"
	dropBtn.BackgroundColor3 = state.drop and Color3.fromRGB(205, 118, 22) or OFF_COLOR
end

local function stopLoot()
	state.loot = false
	state.run += 1
	state.busy = false
	refreshUI()
	restoreAfterStop()
end

local function lootLoop(myRun)
	local function running()
		return state.alive and state.loot and state.run == myRun
	end

	local cycles, emptyRetries = 0, 0
	local lastFloor = getFloor()

	local function floorChanged()
		local f = getFloor()
		if not f then return false end
		if not lastFloor then lastFloor = f end
		return f ~= lastFloor
	end

	local function resetFloor()
		lastFloor = getFloor() or lastFloor
		state.cooldown, state.fails, state.cache = {}, {}, {}
		state.liftPause = 0
		state.pauseDropped = false
		emptyRetries = 0
		local floorPart = findLiftFloor()
		if floorPart and state.liftCF and not isOver(floorPart, state.liftCF.Position) then
			state.liftCF = floorCentre(floorPart) -- the lift moved
		end
		task.spawn(buySelected)
	end

	while running() and cycles < CONFIG.MaxCycles do
		cycles += 1
		if clickExitIfHiding() then task.wait(0.3) continue end
		if not getHRP() then state.lastProgress = os.clock() task.wait(1) continue end -- respawning

		if floorChanged() then
			setStatus("NEW FLOOR")
			returnToLift()
			task.wait(4)
			resetFloor()
			continue
		end

		if os.clock() < state.liftPause then
			setStatus("STAYING IN LIFT")
			if not atLift() then teleportSafe(state.liftCF) end
			local filled = filledSlots()
			if atLift() and (not state.pauseDropped or (filled and #filled > 0)) then
				state.pauseDropped = true
				dropAllSlots(running)
			end
			task.wait(0.3)
			continue
		end
		state.pauseDropped = false

		local got, tries = 0, 0
		while running() and got < CONFIG.ItemsPerTrip and tries < CONFIG.ItemsPerTrip + 3 do
			if os.clock() < state.liftPause or floorChanged() then break end
			local item = findRandomItem()
			if not item then break end
			tries += 1
			state.busy = true
			if grabItem(item, got == 0) then
				got += 1
			elseif isFull() then
				break
			end
		end
		if not running() then break end

		if tries > 0 then
			emptyRetries = 0
			state.busy = true
			setStatus("BACK TO LIFT")
			if returnToLift() then dropAllSlots(running) end
			state.busy = false
		elseif os.clock() >= state.liftPause and not floorChanged() then
			emptyRetries += 1
			state.lastProgress = os.clock()
			setStatus("NO ITEMS " .. emptyRetries .. "/" .. CONFIG.EmptyBeforeNextFloor)
			if emptyRetries >= CONFIG.EmptyBeforeNextFloor then
				if returnToLift() then dropAllSlots(running) end
				if goNextFloor(running) then
					resetFloor()
				else
					task.wait(5) -- try again later
					emptyRetries = 0
				end
			else
				task.wait(1)
			end
			state.cache = {}
		end
		task.wait()
	end
end

local function startLoop()
	state.run += 1
	state.cooldown, state.fails, state.cache = {}, {}, {}
	state.liftPause = 0
	state.lastProgress = os.clock()
	local myRun = state.run
	task.spawn(function()
		local okRun, errRun = pcall(lootLoop, myRun)
		if not okRun then
			warn("[LootPanel] " .. tostring(errRun))
			setStatus("ERROR (check F9)")
		end
		if state.run == myRun then stopLoot() end
	end)
end

lootBtn.MouseButton1Click:Connect(function()
	if state.loot then
		stopLoot()
		setStatus("STOPPED")
		return
	end
	local found = setLiftSpot()
	if not found then
		setStatus("WAIT FOR RESPAWN")
		return
	end
	state.loot = true
	state.drop = false
	setStatus(found)
	refreshUI()
	startLoop()
end)

dropBtn.MouseButton1Click:Connect(function()
	if not state.drop then
		if state.loot then stopLoot() end
		if not setLiftSpot() then return end
	end
	state.drop = not state.drop
	refreshUI()
	if not state.drop then
		setStatus("IDLE")
		restoreAfterStop()
		return
	end
	setStatus("AUTO DROP IN LIFT")
	task.spawn(function()
		while state.alive and state.drop do
			dropAllSlots(function() return state.drop end)
			task.wait(1)
		end
	end)
end)

-- watch the lift countdown, and restart looting if it stalls
task.spawn(function()
	while state.alive do
		pcall(function()
			if not state.loot or not state.liftCF then return end
			if isGoingDown() then
				state.liftPause = os.clock() + 12
				state.lastProgress = os.clock()
				setStatus("LIFT LEAVING - GOING BACK")
				if not atLift() then teleportSafe(state.liftCF) end
			elseif os.clock() - state.lastProgress > CONFIG.StuckSeconds then
				setStatus("STUCK - RESTARTING")
				startLoop()
			end
		end)
		task.wait(0.3)
	end
end)

local function shutdown()
	if not state.alive then return end
	state.alive = false
	state.loot = false
	state.drop = false
	for _, c in ipairs(connections) do c:Disconnect() end
	sg:Destroy()
	restoreAfterStop()
end
env.NaneskShutdown = shutdown
destroyBtn.MouseButton1Click:Connect(shutdown)
