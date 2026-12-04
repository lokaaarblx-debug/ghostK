local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")

local player = Players.LocalPlayer
if not player then return end

local isEnabled = false
local labelChangedConnection = nil
local clonedParts = {}

local function getDisplayPosition(obj)
	if obj:IsA("BasePart") then
		return obj.Position
	elseif obj:IsA("Model") then
		local cf = obj:GetBoundingBox()
		return cf.Position
	end
	local sub = obj:FindFirstChildWhichIsA("BasePart", true)
	return sub and sub.Position or nil
end

local function findClosestKnifeDisplay(root)
	local wd = workspace:FindFirstChild("WeaponDisplays")
	if not wd then return nil end

	local closest = nil
	local shortest = math.huge

	for _, c in ipairs(wd:GetChildren()) do
		if string.find(c.Name, "KnifeDisplay") then
			local p = getDisplayPosition(c)
			if p then
				local d = (p - root.Position).Magnitude
				if d < shortest then
					shortest = d
					closest = c
				end
			end
		end
	end

	return closest
end

local function disableKnifeCollision()
	isEnabled = false
	if labelChangedConnection then
		labelChangedConnection:Disconnect()
		labelChangedConnection = nil
	end
	for _, p in ipairs(clonedParts) do
		if p and p.Parent then
			p:Destroy()
		end
	end
	table.clear(clonedParts)
end

local function createInvisibleCollider(origPart)
	if origPart.Transparency >= 1 then return end

	local clone = origPart:Clone()
	clone:ClearAllChildren()
	clone.Name = "GhostInvisibleCollider"
	clone.CFrame = origPart.CFrame
	clone.Anchored = false
	clone.CanCollide = true
	clone.Transparency = 1
	clone.Massless = true
	clone.Parent = workspace

	local weld = Instance.new("WeldConstraint")
	weld.Part0 = origPart
	weld.Part1 = clone
	weld.Parent = clone

	table.insert(clonedParts, clone)
end

local function enableKnifeCollision()
	local char = player.Character
	local root = char and char:FindFirstChild("HumanoidRootPart")
	if not root then return end

	local pg = player:FindFirstChild("PlayerGui")
	local mg = pg and pg:FindFirstChild("MainGUI")
	local lbl = mg
		and mg:FindFirstChild("Game")
		and mg.Game:FindFirstChild("Inventory")
		and mg.Game.Inventory:FindFirstChild("Main")
		and mg.Game.Inventory.Main:FindFirstChild("Weapons")
		and mg.Game.Inventory.Main.Weapons:FindFirstChild("Equipped")
		and mg.Game.Inventory.Main.Weapons.Equipped:FindFirstChild("Container")
		and mg.Game.Inventory.Main.Weapons.Equipped.Container:FindFirstChild("Knife")
		and mg.Game.Inventory.Main.Weapons.Equipped.Container.Knife:FindFirstChild("Container")
		and mg.Game.Inventory.Main.Weapons.Equipped.Container.Knife.Container:FindFirstChild("ItemName")
		and mg.Game.Inventory.Main.Weapons.Equipped.Container.Knife.Container.ItemName:FindFirstChild("Label")

	if not lbl or lbl.Text ~= "Ghost" then
		disableKnifeCollision()
		return
	end

	local closest = findClosestKnifeDisplay(root)
	if not closest then
		disableKnifeCollision()
		return
	end

	disableKnifeCollision()
	isEnabled = true

	if closest:IsA("BasePart") then
		createInvisibleCollider(closest)
	end

	for _, desc in ipairs(closest:GetDescendants()) do
		if desc:IsA("BasePart") then
			createInvisibleCollider(desc)
		end
	end

	labelChangedConnection = lbl:GetPropertyChangedSignal("Text"):Connect(function()
		if lbl.Text ~= "Ghost" then
			disableKnifeCollision()
		end
	end)
end

UserInputService.InputBegan:Connect(function(input, gp)
	if gp then return end
	if input.KeyCode == Enum.KeyCode.Y then
		if isEnabled then
			disableKnifeCollision()
		else
			enableKnifeCollision()
		end
	end
end)

player.CharacterAdded:Connect(function(char)
	disableKnifeCollision()
	local hum = char:WaitForChild("Humanoid")
	hum.Died:Connect(disableKnifeCollision)
end)
