local tool = script.Parent

local DAMAGE = 999999

tool.Activated:Connect(function()

	local character = tool.Parent
	local player = game.Players:GetPlayerFromCharacter(character)

	if not character then return end

	local root = character:FindFirstChild("HumanoidRootPart")

	if not root then return end

	for _, boss in pairs(workspace.Bosses:GetChildren()) do

		if boss:FindFirstChild("Humanoid") and boss:FindFirstChild("HumanoidRootPart") then

			local distance =
				(root.Position - boss.HumanoidRootPart.Position).Magnitude

			if distance <= 15 then

				-- Efeito
				local explosion = Instance.new("Explosion")
				explosion.Position = boss.HumanoidRootPart.Position
				explosion.BlastRadius = 5
				explosion.Parent = workspace

				-- Golpe mortal
				boss.Humanoid:TakeDamage(DAMAGE)

			end
		end
	end
end)Workspace
 └─ Bosses
      ├─ Sea2Boss
      ├─ Kraken
      └─ DragonBoss

      -- LocalScript
-- Coloque em StarterPlayerScripts

local player = game.Players.LocalPlayer
local gui = Instance.new("ScreenGui")
gui.Name = "MainGui"
gui.Parent = player:WaitForChild("PlayerGui")

-- Botão abrir/fechar
local toggleButton = Instance.new("TextButton")
toggleButton.Parent = gui
toggleButton.Size = UDim2.new(0,120,0,40)
toggleButton.Position = UDim2.new(0,20,0,20)
toggleButton.BackgroundColor3 = Color3.fromRGB(30,30,30)
toggleButton.TextColor3 = Color3.fromRGB(255,255,255)
toggleButton.Text = "Abrir GUI"
toggleButton.TextScaled = true

-- Frame principal
local mainFrame = Instance.new("Frame")
mainFrame.Parent = gui
mainFrame.Size = UDim2.new(0,300,0,250)
mainFrame.Position = UDim2.new(0.5,-150,0.5,-125)
mainFrame.BackgroundColor3 = Color3.fromRGB(40,40,40)
mainFrame.Visible = false

-- Título
local title = Instance.new("TextLabel")
title.Parent = mainFrame
title.Size = UDim2.new(1,0,0,40)
title.BackgroundTransparency = 1
title.Text = "Sailor Piece GUI"
title.TextColor3 = Color3.fromRGB(255,255,255)
title.TextScaled = true

-- Botão exemplo
local farmButton = Instance.new("TextButton")
farmButton.Parent = mainFrame
farmButton.Size = UDim2.new(0,200,0,50)
farmButton.Position = UDim2.new(0.5,-100,0,70)
farmButton.BackgroundColor3 = Color3.fromRGB(0,170,255)
farmButton.Text = "Auto Farm"
farmButton.TextScaled = true
farmButton.TextColor3 = Color3.fromRGB(255,255,255)

-- Abrir e fechar GUI
local opened = false

toggleButton.MouseButton1Click:Connect(function()

	opened = not opened

	mainFrame.Visible = opened

	if opened then
		toggleButton.Text = "Fechar GUI"
	else
		toggleButton.Text = "Abrir GUI"
	end
end)

-- Exemplo botão
farmButton.MouseButton1Click:Connect(function()
	print("Auto Farm ativado")
end)
