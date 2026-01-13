-- PUXAR ESTRUTURAS PARA SPAWN
local spawnPoint

for _, v in pairs(workspace:GetDescendants()) do
	if v:IsA("SpawnLocation") then
		spawnPoint = v
		break
	end
end

if not spawnPoint then
	warn("SpawnPoint não encontrado!")
	return
end

for _, part in pairs(workspace:GetDescendants()) do
	if part:IsA("BasePart") and not part.Anchored and part.Parent ~= spawnPoint then
		part.CFrame = spawnPoint.CFrame + Vector3.new(math.random(-5,5), 3, math.random(-5,5))
	end
end
-- FLY SCRIPT
local player = game.Players.LocalPlayer
local char = player.Character or player.CharacterAdded:Wait()
local hrp = char:WaitForChild("HumanoidRootPart")
local uis = game:GetService("UserInputService")
local run = game:GetService("RunService")

local flying = false
local speed = 50
local bv, bg

uis.InputBegan:Connect(function(input)
	if input.KeyCode == Enum.KeyCode.F then
		flying = not flying

		if flying then
			bv = Instance.new("BodyVelocity", hrp)
			bg = Instance.new("BodyGyro", hrp)

			bv.MaxForce = Vector3.new(9e9,9e9,9e9)
			bg.MaxTorque = Vector3.new(9e9,9e9,9e9)

			run.RenderStepped:Connect(function()
				if flying then
					bv.Velocity = workspace.CurrentCamera.CFrame.LookVector * speed
					bg.CFrame = workspace.CurrentCamera.CFrame
				end
			end)
		else
			if bv then bv:Destroy() end
			if bg then bg:Destroy() end
		end
	end
end)
