--[[ 
Crie um LocalScript em StarterPlayerScripts com este código.
Ele exibe uma tela de carregamento com "thzin hub" em RGB,
depois mostra um HUB movel com mesmo nome e botão para ativar/desativar hitbox.
--]]

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local player = Players.LocalPlayer

-- RGB effect function
local function getRainbowColor(t)
    local r = math.sin(t) * 0.5 + 0.5
    local g = math.sin(t + 2) * 0.5 + 0.5
    local b = math.sin(t + 4) * 0.5 + 0.5
    return Color3.new(r, g, b)
end

-- Create Loading Screen
local loadingGui = Instance.new("ScreenGui")
loadingGui.IgnoreGuiInset = true
loadingGui.Name = "ThzinLoadingGui"
loadingGui.ResetOnSpawn = false

local loadingText = Instance.new("TextLabel")
loadingText.Parent = loadingGui
loadingText.Size = UDim2.new(1,0,1,0)
loadingText.Position = UDim2.new(0,0,0,0)
loadingText.BackgroundTransparency = 1
loadingText.Text = "thzin hub"
loadingText.Font = Enum.Font.GothamBlack
loadingText.TextScaled = true
loadingText.TextStrokeTransparency = 0.2
loadingText.TextStrokeColor3 = Color3.new(0,0,0)
loadingText.TextColor3 = Color3.fromRGB(255,255,255)

loadingGui.Parent = game:GetService("CoreGui")

-- Animate RGB loading text and remove after 2.5s
spawn(function()
    local t = 0
    while t < 2.5 do
        loadingText.TextColor3 = getRainbowColor(os.clock()*2)
        t = t + task.wait()
    end
    loadingGui:Destroy()
end)

-- Wait for character to load
if not player.Character or not player.Character:FindFirstChild("HumanoidRootPart") then
    player.CharacterAdded:Wait()
end

-- Create HUB GUI (smaller and draggable)
local hubGui = Instance.new("ScreenGui")
hubGui.Name = "ThzinHubGui"
hubGui.IgnoreGuiInset = true
hubGui.ResetOnSpawn = false
hubGui.Parent = game:GetService("CoreGui")

local hubFrame = Instance.new("Frame")
hubFrame.Size = UDim2.new(0,260,0,130) -- Reduzido
hubFrame.Position = UDim2.new(0.5,-130,0.5,-65)
hubFrame.BackgroundColor3 = Color3.fromRGB(30,30,30)
hubFrame.BackgroundTransparency = 0.1
hubFrame.BorderSizePixel = 0
hubFrame.AnchorPoint = Vector2.new(0.5,0.5)
hubFrame.Parent = hubGui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0,16)
corner.Parent = hubFrame

-- Draggable logic
local dragging, dragInput, dragStart, startPos

hubFrame.Active = true
hubFrame.Draggable = false -- Deprecated, so we implement custom drag
hubFrame.Selectable = true

hubFrame.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPos = hubFrame.Position

        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                dragging = false
            end
        end)
    end
end)

hubFrame.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
        dragInput = input
    end
end)

UIS.InputChanged:Connect(function(input)
    if input == dragInput and dragging then
        local delta = input.Position - dragStart
        hubFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
    end
end)

local hubTitle = Instance.new("TextLabel")
hubTitle.Parent = hubFrame
hubTitle.Size = UDim2.new(1,0,0,40)
hubTitle.Position = UDim2.new(0,0,0,0)
hubTitle.BackgroundTransparency = 1
hubTitle.Text = "thzin hub"
hubTitle.Font = Enum.Font.GothamBlack
hubTitle.TextScaled = true
hubTitle.TextStrokeTransparency = 0.2
hubTitle.TextStrokeColor3 = Color3.new(0,0,0)
hubTitle.TextColor3 = Color3.new(1,1,1)

local hitboxBtn = Instance.new("TextButton")
hitboxBtn.Parent = hubFrame
hitboxBtn.Size = UDim2.new(0.7,0,0,38)
hitboxBtn.Position = UDim2.new(0.15,0,0.62,0)
hitboxBtn.BackgroundColor3 = Color3.fromRGB(0, 170, 255)
hitboxBtn.Text = "Ativar Hitbox"
hitboxBtn.Font = Enum.Font.GothamSemibold
hitboxBtn.TextScaled = true
hitboxBtn.TextColor3 = Color3.fromRGB(255,255,255)
hitboxBtn.AutoButtonColor = true

local btnCorner = Instance.new("UICorner")
btnCorner.CornerRadius = UDim.new(0,10)
btnCorner.Parent = hitboxBtn

-- Animate RGB titles
spawn(function()
    while true do
        local color = getRainbowColor(os.clock()*2)
        hubTitle.TextColor3 = color
        loadingText.TextColor3 = color
        task.wait()
    end
end)

-- Hitbox logic
local hitboxOn = false
local originalSize
local bigSize = Vector3.new(10,10,10)

local function getHRP()
    local char = player.Character or player.CharacterAdded:Wait()
    return char:FindFirstChild("HumanoidRootPart")
end

local function setHitbox(state)
    local hrp = getHRP()
    if hrp then
        if state then
            if not originalSize then originalSize = hrp.Size end
            hrp.Size = bigSize
            hitboxBtn.Text = "Desativar Hitbox"
        else
            if originalSize then hrp.Size = originalSize end
            hitboxBtn.Text = "Ativar Hitbox"
        end
    end
    hitboxOn = state
end

hitboxBtn.MouseButton1Click:Connect(function()
    setHitbox(not hitboxOn)
end)

UIS.InputBegan:Connect(function(input, processed)
    if processed then return end
    if input.KeyCode == Enum.KeyCode.V then
        setHitbox(true)
    end
end)
UIS.InputEnded:Connect(function(input, processed)
    if input.KeyCode == Enum.KeyCode.V then
        setHitbox(false)
    end
end)

-- Reset on respawn
player.CharacterAdded:Connect(function(char)
    char:WaitForChild("HumanoidRootPart")
    originalSize = nil
    if hitboxOn then
        setHitbox(true)
    end
end)
