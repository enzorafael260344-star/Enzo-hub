# Enzo-hub
Meu primeiro script roblox
--[[
    Painel Script.lua - Auto Farm Chest + ESP + Velocidade
    Estilo Visual HACK
]]

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

-- Variáveis
local ESPEnabled = true
local FarmEnabled = false
local SpeedValue = 16
local DistanceEnabled = true
local Chests = {}
local PlayerList = {}

-- Criando a interface
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "HackPanel"
ScreenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")

-- Função para criar o painel principal
local function CreatePanel()
    local Frame = Instance.new("Frame")
    Frame.Name = "MainFrame"
    Frame.Size = UDim2.new(0, 350, 0, 500)
    Frame.Position = UDim2.new(0.5, -175, 0.5, -250)
    Frame.BackgroundColor3 = Color3.fromRGB(10, 10, 20)
    Frame.BackgroundTransparency = 0.15
    Frame.BorderSizePixel = 2
    Frame.BorderColor3 = Color3.fromRGB(0, 255, 0)
    Frame.ClipsDescendants = true
    Frame.Parent = ScreenGui

    -- Título
    local Title = Instance.new("TextLabel")
    Title.Size = UDim2.new(1, 0, 0, 40)
    Title.BackgroundColor3 = Color3.fromRGB(0, 255, 0)
    Title.BackgroundTransparency = 0.3
    Title.Text = "⚡ HACK PANEL ⚡"
    Title.TextColor3 = Color3.fromRGB(0, 255, 0)
    Title.TextScaled = true
    Title.Font = Enum.Font.Barcode
    Title.Parent = Frame

    -- Botão Auto Farm Chest
    local FarmButton = Instance.new("TextButton")
    FarmButton.Size = UDim2.new(0.9, 0, 0, 40)
    FarmButton.Position = UDim2.new(0.05, 0, 0.1, 0)
    FarmButton.BackgroundColor3 = Color3.fromRGB(0, 255, 0)
    FarmButton.BackgroundTransparency = 0.5
    FarmButton.Text = "🔓 AUTO FARM CHEST"
    FarmButton.TextColor3 = Color3.fromRGB(0, 255, 0)
    FarmButton.TextScaled = true
    FarmButton.Font = Enum.Font.Code
    FarmButton.Parent = Frame

    -- Status do Farm
    local FarmStatus = Instance.new("TextLabel")
    FarmStatus.Size = UDim2.new(0.9, 0, 0, 20)
    FarmStatus.Position = UDim2.new(0.05, 0, 0.18, 0)
    FarmStatus.BackgroundTransparency = 1
    FarmStatus.Text = "Status: OFF"
    FarmStatus.TextColor3 = Color3.fromRGB(255, 0, 0)
    FarmStatus.TextScaled = true
    FarmStatus.Font = Enum.Font.Code
    FarmStatus.Parent = Frame

    -- ESP Box Verde
    local ESPButton = Instance.new("TextButton")
    ESPButton.Size = UDim2.new(0.9, 0, 0, 40)
    ESPButton.Position = UDim2.new(0.05, 0, 0.23, 0)
    ESPButton.BackgroundColor3 = Color3.fromRGB(0, 255, 0)
    ESPButton.BackgroundTransparency = 0.5
    ESPButton.Text = "📦 ESP BOX VERDE"
    ESPButton.TextColor3 = Color3.fromRGB(0, 255, 0)
    ESPButton.TextScaled = true
    ESPButton.Font = Enum.Font.Code
    ESPButton.Parent = Frame

    -- ESP Distância
    local DistanceButton = Instance.new("TextButton")
    DistanceButton.Size = UDim2.new(0.9, 0, 0, 40)
    DistanceButton.Position = UDim2.new(0.05, 0, 0.36, 0)
    DistanceButton.BackgroundColor3 = Color3.fromRGB(0, 255, 0)
    DistanceButton.BackgroundTransparency = 0.5
    DistanceButton.Text = "📏 ESP DISTÂNCIA"
    DistanceButton.TextColor3 = Color3.fromRGB(0, 255, 0)
    DistanceButton.TextScaled = true
    DistanceButton.Font = Enum.Font.Code
    DistanceButton.Parent = Frame

    -- Input Velocidade
    local SpeedLabel = Instance.new("TextLabel")
    SpeedLabel.Size = UDim2.new(0.3, 0, 0, 30)
    SpeedLabel.Position = UDim2.new(0.05, 0, 0.49, 0)
    SpeedLabel.BackgroundTransparency = 1
    SpeedLabel.Text = "Velocidade:"
    SpeedLabel.TextColor3 = Color3.fromRGB(0, 255, 0)
    SpeedLabel.TextScaled = true
    SpeedLabel.Font = Enum.Font.Code
    SpeedLabel.Parent = Frame

    local SpeedInput = Instance.new("TextBox")
    SpeedInput.Size = UDim2.new(0.5, 0, 0, 30)
    SpeedInput.Position = UDim2.new(0.4, 0, 0.49, 0)
    SpeedInput.BackgroundColor3 = Color3.fromRGB(0, 255, 0)
    SpeedInput.BackgroundTransparency = 0.3
    SpeedInput.Text = "16"
    SpeedInput.TextColor3 = Color3.fromRGB(0, 255, 0)
    SpeedInput.TextScaled = true
    SpeedInput.Font = Enum.Font.Code
    SpeedInput.PlaceholderText = "Digite a velocidade"
    SpeedInput.Parent = Frame

    -- Container dos botões de tamanho
    local SizeContainer = Instance.new("Frame")
    SizeContainer.Size = UDim2.new(1, 0, 0, 40)
    SizeContainer.Position = UDim2.new(0, 0, 0.6, 0)
    SizeContainer.BackgroundTransparency = 1
    SizeContainer.Parent = Frame

    -- Botões de tamanho
    local SmallButton = Instance.new("TextButton")
    SmallButton.Size = UDim2.new(0.3, -5, 1, 0)
    SmallButton.Position = UDim2.new(0.01, 0, 0, 0)
    SmallButton.BackgroundColor3 = Color3.fromRGB(0, 255, 0)
    SmallButton.BackgroundTransparency = 0.5
    SmallButton.Text = "SMALL"
    SmallButton.TextColor3 = Color3.fromRGB(0, 255, 0)
    SmallButton.TextScaled = true
    SmallButton.Font = Enum.Font.Code
    SmallButton.Parent = SizeContainer

    local AverageButton = Instance.new("TextButton")
    AverageButton.Size = UDim2.new(0.3, -5, 1, 0)
    AverageButton.Position = UDim2.new(0.35, 0, 0, 0)
    AverageButton.BackgroundColor3 = Color3.fromRGB(0, 255, 0)
    AverageButton.BackgroundTransparency = 0.5
    AverageButton.Text = "AVERAGE"
    AverageButton.TextColor3 = Color3.fromRGB(0, 255, 0)
    AverageButton.TextScaled = true
    AverageButton.Font = Enum.Font.Code
    AverageButton.Parent = SizeContainer

    local BigButton = Instance.new("TextButton")
    BigButton.Size = UDim2.new(0.3, -5, 1, 0)
    BigButton.Position = UDim2.new(0.69, 0, 0, 0)
    BigButton.BackgroundColor3 = Color3.fromRGB(0, 255, 0)
    BigButton.BackgroundTransparency = 0.5
    BigButton.Text = "BIG"
    BigButton.TextColor3 = Color3.fromRGB(0, 255, 0)
    BigButton.TextScaled = true
    BigButton.Font = Enum.Font.Code
    BigButton.Parent = SizeContainer

    -- Botão Fechar
    local CloseButton = Instance.new("TextButton")
    CloseButton.Size = UDim2.new(0, 30, 0, 30)
    CloseButton.Position = UDim2.new(1, -35, 0, 5)
    CloseButton.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
    CloseButton.Text = "X"
    CloseButton.TextColor3 = Color3.fromRGB(255, 255, 255)
    CloseButton.TextScaled = true
    CloseButton.Font = Enum.Font.Code
    CloseButton.Parent = Frame

    -- Funções
    local function UpdatePanelSize(size)
        local newSize
        if size == "Small" then
            newSize = UDim2.new(0, 250, 0, 380)
        elseif size == "Average" then
            newSize = UDim2.new(0, 350, 0, 500)
        elseif size == "Big" then
            newSize = UDim2.new(0, 500, 0, 650)
        end
        
        TweenService:Create(Frame, TweenInfo.new(0.3, Enum.EasingStyle.Quad), {
            Size = newSize
        }):Play()
    end

    -- Eventos dos botões
    FarmButton.MouseButton1Click:Connect(function()
        FarmEnabled = not FarmEnabled
        FarmStatus.Text = "Status: " .. (FarmEnabled and "ON" or "OFF")
        FarmStatus.TextColor3 = FarmEnabled and Color3.fromRGB(0, 255, 0) or Color3.fromRGB(255, 0, 0)
    end)

    ESPButton.MouseButton1Click:Connect(function()
        ESPEnabled = not ESPEnabled
    end)

    DistanceButton.MouseButton1Click:Connect(function()
        DistanceEnabled = not DistanceEnabled
    end)

    SpeedInput.FocusLost:Connect(function(enterPressed)
        if enterPressed then
            local num = tonumber(SpeedInput.Text)
            if num and num > 0 then
                SpeedValue = num
            else
                SpeedInput.Text = tostring(SpeedValue)
            end
        end
    end)

    SmallButton.MouseButton1Click:Connect(function()
        UpdatePanelSize("Small")
    end)

    AverageButton.MouseButton1Click:Connect(function()
        UpdatePanelSize("Average")
    end)

    BigButton.MouseButton1Click:Connect(function()
        UpdatePanelSize("Big")
    end)

    CloseButton.MouseButton1Click:Connect(function()
        ScreenGui:Destroy()
    end)

    -- Função para arrastar
    local dragging
    local dragInput
    local dragStart
    local startPos

    Frame.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = true
            dragStart = input.Position
            startPos = Frame.Position
            
            input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then
                    dragging = false
                end
            end)
        end
    end)

    Frame.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseMovement then
            dragInput = input
        end
    end)

    UserInputService.InputChanged:Connect(function(input)
        if input == dragInput and dragging then
            local delta = input.Position - dragStart
            Frame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
        end
    end)

    return Frame
end

CreatePanel()

-- Sistema de ESP
local ESPLines = {}
local ESPTexts = {}

local function CreateESP(part)
    if ESPLines[part] then return end
    
    local box = Instance.new("BoxHandleAdornment")
    box.Size = Vector3.new(4, 6, 4)
    box.Adornee = part
    box.AlwaysOnTop = true
    box.ZIndex = 10
    box.Color3 = Color3.fromRGB(0, 255, 0)
    box.Transparency = 0.5
    box.Parent = part
    
    local line = Instance.new("LineHandleAdornment")
    line.Adornee = part
    line.AlwaysOnTop = true
    line.ZIndex = 10
    line.Color3 = Color3.fromRGB(0, 255, 0)
    line.Transparency = 0.3
    line.Parent = part
    
    local text = Instance.new("BillboardGui")
    text.Size = UDim2.new(0, 200, 0, 30)
    text.Adornee = part
    text.AlwaysOnTop = true
    text.StudsOffset = Vector3.new(0, 3, 0)
    text.Parent = part
    
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, 0, 1, 0)
    label.BackgroundTransparency = 1
    label.Text = "CHEST"
    label.TextColor3 = Color3.fromRGB(0, 255, 0)
    label.TextScaled = true
    label.Font = Enum.Font.Code
    label.Parent = text
    
    ESPLines[part] = {box, line, text}
end

local function RemoveESP(part)
    if ESPLines[part] then
        for _, obj in pairs(ESPLines[part]) do
            obj:Destroy()
        end
        ESPLines[part] = nil
    end
end

-- Sistema de Distância entre players
local DistanceLabels = {}

local function CreateDistanceLabel(player)
    if not player.Character then return end
    
    local label = Instance.new("BillboardGui")
    label.Size = UDim2.new(0, 150, 0, 30)
    label.Adornee = player.Character
    label.AlwaysOnTop = true
    label.StudsOffset = Vector3.new(0, 2.5, 0)
    label.Parent = player.Character
    
    local text = Instance.new("TextLabel")
    text.Size = UDim2.new(1, 0, 1, 0)
    text.BackgroundTransparency = 1
    text.Text = "0m"
    text.TextColor3 = Color3.fromRGB(0, 255, 0)
    text.TextScaled = true
    text.Font = Enum.Font.Code
    text.Parent = label
    
    DistanceLabels[player] = text
end

-- Função de Farm
local function FarmChests()
    while FarmEnabled do
        local nearestChest = nil
        local nearestDist = math.huge
        
        for _, chest in pairs(workspace:GetDescendants()) do
            if chest:IsA("Model") and chest.Name:lower():find("chest") then
                local root = chest:FindFirstChild("HumanoidRootPart") or chest:FindFirstChild("Head")
                if root then
                    local dist = (root.Position - LocalPlayer.Character.HumanoidRootPart.Position).Magnitude
                    if dist < nearestDist then
                        nearestDist = dist
                        nearestChest = chest
                    end
                end
            end
        end
        
        if nearestChest and LocalPlayer.Character then
            local root = nearestChest:FindFirstChild("HumanoidRootPart") or nearestChest:FindFirstChild("Head")
            if root then
                local hum = LocalPlayer.Character:FindFirstChild("Humanoid")
                if hum then
                    hum:MoveTo(root.Position)
                    hum.WalkSpeed = SpeedValue
                end
            end
        end
        
        wait(0.1)
    end
end

-- Loop principal
RunService.RenderStepped:Connect(function()
    -- Auto Farm
    if FarmEnabled then
        task.spawn(FarmChests)
    end
    
    -- ESP Baús
    for _, obj in pairs(workspace:GetDescendants()) do
        if obj:IsA("Model") and obj.Name:lower():find("chest") then
            local root = obj:FindFirstChild("HumanoidRootPart") or obj:FindFirstChild("Head")
            if root and ESPEnabled then
                CreateESP(root)
            elseif not ESPEnabled and root then
                RemoveESP(root)
            end
        end
    end
    
    -- Distância Players
    if DistanceEnabled then
        for _, player in pairs(Players:GetPlayers()) do
            if player ~= LocalPlayer and player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
                local dist = (player.Character.HumanoidRootPart.Position - LocalPlayer.Character.HumanoidRootPart.Position).Magnitude
                local label = DistanceLabels[player]
                if not label or not label.Parent then
                    CreateDistanceLabel(player)
                    label = DistanceLabels[player]
                end
                if label then
                    label.Text = string.format("%.1fm", dist)
                end
            end
        end
    end
end)

-- Limpeza automática
LocalPlayer.CharacterAdded:Connect(function()
    for part in pairs(ESPLines) do
        RemoveESP(part)
    end
    DistanceLabels = {}
end)
