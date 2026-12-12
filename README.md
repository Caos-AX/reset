
-- BOTÃO PARA EXECUTAR REMOTEEVENTS
-- LocalScript em StarterPlayer > StarterPlayerScripts

local Players = game:GetService("Players")
local player = Players.LocalPlayer

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "RemoteEventButton"
screenGui.ResetOnSpawn = false
screenGui.Parent = player:WaitForChild("PlayerGui")

-- PAINEL EXTERNO
local panel = Instance.new("Frame")
panel.Name = "MainPanel"
panel.Size = UDim2.new(0, 180, 0, 78)
panel.Position = UDim2.new(0.5, -90, 0.5, -39)
panel.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
panel.BorderSizePixel = 0
panel.Active = true
panel.Draggable = true
panel.Parent = screenGui

local panelCorner = Instance.new("UICorner")
panelCorner.CornerRadius = UDim.new(0, 12)
panelCorner.Parent = panel

local panelStroke = Instance.new("UIStroke")
panelStroke.Color = Color3.fromRGB(180, 0, 0)
panelStroke.Thickness = 2
panelStroke.Parent = panel

local button = Instance.new("TextButton")
button.Name = "ExecuteButton"
button.Size = UDim2.new(0, 150, 0, 48)
button.Position = UDim2.new(0.5, -75, 0.5, -24)
button.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
button.TextColor3 = Color3.fromRGB(255, 255, 255)
button.TextSize = 16
button.Text = "CAOS"
button.Active = true
button.Draggable = false
button.Parent = panel

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 10)
corner.Parent = button

button.MouseButton1Click:Connect(function()

    local descendants = game:GetDescendants()

    for i = 1, #descendants do
        local v = descendants[i]
        if v.ClassName == "RemoteEvent" then
            v:FireServer()
        end
    end

end)
