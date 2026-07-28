-- Garante a limpeza de painéis antigos para não acumular na tela do celular
if game:GetService("CoreGui"):FindFirstChild("DarknessHubPremium") then
    game:GetService("CoreGui").DarknessHubPremium:Destroy()
end

-- ================= CONFIGURAÇÕES GLOBAIS =================
_G.AutoFarm = false
_G.KeyAprovada = false
_G.AutoStatus = false

local MonstroSelecionado = "Bandit"
local QuestNome = "BanditQuest1"
local QuestID = 1

-- Serviços do Roblox
local Players = game:GetService("Players")
local Workspace = game:GetService("Workspace")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local VirtualUser = game:GetService("VirtualUser")
local LocalPlayer = Players.LocalPlayer

-- TABELA DE CONFIGURAÇÃO AUTOMÁTICA DE QUESTS (Adicione mais conforme subir de nível)
local ListaDeMonstros = {
    ["Bandit"] = {Quest = "BanditQuest1", ID = 1},
    ["Monkey"] = {Quest = "JungleQuest", ID = 1},
    ["Gorilla"] = {Quest = "JungleQuest", ID = 2},
    ["Pirate"] = {Quest = "BuggyQuest1", ID = 1},
    ["Brute"] = {Quest = "BuggyQuest1", ID = 2}
}

-- ================= ANTI-AFK NATIVO =================
LocalPlayer.Idled:Connect(function()
    VirtualUser:Button1Down(Vector2.new(0,0), Workspace.CurrentCamera.CFrame)
    task.wait(1)
end)

-- ================= FUNÇÕES DO AUTO FARM ULTRA RÁPIDO =================
function TemQuestAtiva()
    local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")
    if PlayerGui:FindFirstChild("Main") and PlayerGui.Main:FindFirstChild("Quest") then
        return PlayerGui.Main.Quest.Visible
    end
    return false
end

function PegarMissao()
    if not TemQuestAtiva() then
        local RemoteQuest = ReplicatedStorage:FindFirstChild("Remotes") and ReplicatedStorage.Remotes:FindFirstChild("CommF_")
        if RemoteQuest then
            RemoteQuest:InvokeServer("StartQuest", QuestNome, QuestID)
        end
    end
end

function AtacarRapido()
    local RemoteCombat = ReplicatedStorage:FindFirstChild("Remotes") and ReplicatedStorage.Remotes:FindFirstChild("CommF_")
    if RemoteCombat then
        RemoteCombat:InvokeServer("Attack")
    end
end

-- ================= LOOP DO AUTO FARM =================
function IniciarAutoFarm()
    task.spawn(function()
        while _G.AutoFarm do
            task.wait()
            
            if not _G.KeyAprovada then _G.AutoFarm = false break end
            
            if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") and LocalPlayer.Character.Humanoid.Health > 0 then
                
                -- Sincroniza a Missão com o Monstro que você escolheu no menu do celular
                if ListaDeMonstros[MonstroSelecionado] then
                    QuestNome = ListaDeMonstros[MonstroSelecionado].Quest
                    QuestID = ListaDeMonstros[MonstroSelecionado].ID
                    PegarMissao()
                end
                
                -- Busca o Inimigo no mapa
                local Inimigo = nil
                for _, v in pairs(Workspace.Enemies:GetChildren()) do
                    if v.Name == MonstroSelecionado and v:FindFirstChild("Humanoid") and v.Humanoid.Health > 0 then
                        Inimigo = v
                        break
                    end
                end
                
                -- Se não achar no Workspace, busca na área de Spawn de NPCs
                if not Inimigo then
                    for _, v in pairs(Workspace.NPCs:GetChildren()) do
                        if v.Name == MonstroSelecionado and v:FindFirstChild("Humanoid") and v.Humanoid.Health > 0 then
                            Inimigo = v
                            break
                        end
                    end
                end
                
                -- Teletransporte e Ataque
                if Inimigo and Inimigo:FindFirstChild("HumanoidRootPart") then
                    if LocalPlayer.Character.HumanoidRootPart:FindFirstChild("BodyVelocity") == nil then
                        local bv = Instance.new("BodyVelocity")
                        bv.Velocity = Vector3.new(0,0,0)
                        bv.MaxForce = Vector3.new(9e9, 9e9, 9e9)
                        bv.Parent = LocalPlayer.Character.HumanoidRootPart
                    end
                    -- Cola 4 blocos acima do monstro selecionado
                    LocalPlayer.Character.HumanoidRootPart.CFrame = Inimigo.HumanoidRootPart.CFrame * CFrame.new(0, 4, 0)
                    AtacarRapido()
                else
                    -- Limpa a gravidade se o monstro sumir
                    if LocalPlayer.Character.HumanoidRootPart:FindFirstChild("BodyVelocity") then
                        LocalPlayer.Character.HumanoidRootPart.BodyVelocity:Destroy()
                    end
                end
            end
        end
        if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") and LocalPlayer.Character.HumanoidRootPart:FindFirstChild("BodyVelocity") then
            LocalPlayer.Character.HumanoidRootPart.BodyVelocity:Destroy()
        end
    end)
end

-- ================= LOOP DO AUTO STATUS =================
task.spawn(function()
    while true do
        task.wait(1)
        if _G.AutoStatus and _G.KeyAprovada then
            local RemoteStatus = ReplicatedStorage:FindFirstChild("Remotes") and ReplicatedStorage.Remotes:FindFirstChild("CommF_")
            if RemoteStatus then
                -- Distribui 1 ponto por vez equilibrando os três status principais
                RemoteStatus:InvokeServer("AddPoint", "Melee", 1)
                RemoteStatus:InvokeServer("Defense", 1)
                RemoteStatus:InvokeServer("Sword", 1)
            end
        end
    end
end)

-- ================= INTERFACE GRÁFICA NATIVA OPTIMIZADA =================
local ScreenGui = Instance.new("ScreenGui")
local MainFrame = Instance.new("Frame")
local Title = Instance.new("TextLabel")
local KeyInput = Instance.new("TextBox")
local VerifyBtn = Instance.new("TextButton")
local FarmToggleBtn = Instance.new("TextButton")
local StatusToggleBtn = Instance.new("TextButton")
local DropdownBtn = Instance.new("TextButton")
local StatusLabel = Instance.new("TextLabel")

ScreenGui.Name = "DarknessHubPremium"
ScreenGui.Parent = game:GetService("CoreGui")
ScreenGui.ResetOnSpawn = false

MainFrame.Name = "MainFrame"
MainFrame.Parent = ScreenGui
MainFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 25)
MainFrame.Position = UDim2.new(0.5, -130, 0.5, -125)
MainFrame.Size = UDim2.new(0, 260, 0, 260)
MainFrame.Active = true
MainFrame.Draggable = true

Title.Parent = MainFrame
Title.BackgroundColor3 = Color3.fromRGB(30, 30, 35)
Title.Size = UDim2.new(1, 0, 0, 35)
Title.Font = Enum.Font.SourceSansBold
Title.Text = "DARKNESS HUB PREMIUM v2"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.TextSize = 15

-- Input da Chave
KeyInput.Parent = MainFrame
KeyInput.BackgroundColor3 = Color3.fromRGB(35, 35, 40)
KeyInput.Position = UDim2.new(0.05, 0, 0.18, 0)
KeyInput.Size = UDim2.new(0.9, 0, 0, 30)
KeyInput.Font = Enum.Font.SourceSans
KeyInput.PlaceholderText = "Insira a Key (DARKNESS)..."
KeyInput.Text = ""
KeyInput.TextColor3 = Color3.fromRGB(255, 255, 255)
KeyInput.TextSize = 14

-- Botão Verificar Key
VerifyBtn.Parent = MainFrame
VerifyBtn.BackgroundColor3 = Color3.fromRGB(0, 120, 50)
VerifyBtn.Position = UDim2.new(0.05, 0, 0.32, 0)
VerifyBtn.Size = UDim2.new(0.9, 0, 0, 30)
VerifyBtn.Font = Enum.Font.SourceSansBold
VerifyBtn.Text = "VERIFICAR CHAVE"
VerifyBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
VerifyBtn.TextSize = 13

-- Botão Seletor de Monstros (Muda o monstro ao clicar)
local MonstrosDisponiveis = {"Bandit", "Monkey", "Gorilla", "Pirate", "Brute"}
local IndexAtual = 1

DropdownBtn.Parent = MainFrame
DropdownBtn.BackgroundColor3 = Color3.fromRGB(45, 45, 50)
DropdownBtn.Position = UDim2.new(0.05, 0, 0.48, 0)
DropdownBtn.Size = UDim2.new(0.9, 0, 0, 30)
DropdownBtn.Font = Enum.Font.SourceSansBold
DropdownBtn.Text = "ALVO: " .. MonstroSelecionado .. " 🔄"
DropdownBtn.TextColor3 = Color3.fromRGB(240, 240, 240)
DropdownBtn.TextSize = 13

DropdownBtn.MouseButton1Click:Connect(function()
    IndexAtual = IndexAtual + 1
    if IndexAtual > #MonstrosDisponiveis then IndexAtual = 1 end
    MonstroSelecionado = MonstrosDisponiveis[IndexAtual]
    DropdownBtn.Text = "ALVO: " .. MonstroSelecionado .. " 🔄"
end)

-- Botão Auto Farm
FarmToggleBtn.Parent = MainFrame
FarmToggleBtn.BackgroundColor3 = Color3.fromRGB(70, 70, 70)
FarmToggleBtn.Position = UDim2.new(0.05, 0, 0.63, 0)
FarmToggleBtn.Size = UDim2.new(0.9, 0, 0, 32)
FarmToggleBtn.Font = Enum.Font.SourceSansBold
FarmToggleBtn.Text = "AUTO FARM: BLOQUEADO 🔒"
FarmToggleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
FarmToggleBtn.TextSize = 13

-- Botão Auto Status
StatusToggleBtn.Parent = MainFrame
StatusToggleBtn.BackgroundColor3 = Color3.fromRGB(70, 70, 70)
StatusToggleBtn.Position = UDim2.new(0.05, 0, 0.78, 0)
StatusToggleBtn.Size = UDim2.new(0.9, 0, 0, 32)
StatusToggleBtn.Font = Enum.Font.SourceSansBold
StatusToggleBtn.Text = "AUTO STATUS: DESATIVADO"
StatusToggleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
StatusToggleBtn.TextSize = 13

-- Feedback de Status
StatusLabel.Parent = MainFrame
StatusLabel.BackgroundTransparency = 1
StatusLabel.Position = UDim2.new(0, 0, 0.91, 0)
StatusLabel.Size = UDim2.new(1, 0, 0, 20)
StatusLabel.Font = Enum.Font.SourceSansItalic
StatusLabel.Text = "Insira a chave para liberar o menu."
StatusLabel.TextColor3 = Color3.fromRGB(180, 180, 180)
StatusLabel.TextSize = 11

-- Configuração dos Cliques do Menu
VerifyBtn.MouseButton1Click:Connect(function()
    if KeyInput.Text == "DARKNESS" then
        _G.KeyAprovada = true
        StatusLabel.Text = "Acesso Premium Liberado com Sucesso!"
        StatusLabel.TextColor3 = Color3.fromRGB(0, 255, 100)
        VerifyBtn.BackgroundColor3 = Color3.fromRGB(35, 35, 40)
