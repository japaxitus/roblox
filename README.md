local RunService = game:GetService("RunService")
local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local HttpService = game:GetService("HttpService")
local GuiService = game:GetService("GuiService")
local player = Players.LocalPlayer
local camera = workspace.CurrentCamera

-- --- CONFIGURAÇÕES GERAIS ---
local Settings = {
    -- Interface (definido antes de todas as funcoes)
    MenuToggleKey = Enum.KeyCode.RightShift,
    DockX = 0.025,
    DockY = 0.48,
    HideDockOnMinimize = false,
    -- Dimensoes da janela em pixels (antes da escala visual)
    MenuWidth = 950,
    MenuHeight = 520,
    MenuScale = 93, -- 75 a 115 por cento
    MenuOpacity = 75, -- 20 a 100 por cento
    -- Aimbot
    AimbotEnabled = false,
    AimbotNPCs = false,
    AimMethod = "Mouse",
    TeamCheck = false,
    VisibleCheck = false,
    ShowFOV = false,
    FOVRadius = 100,
    FOVColor = Color3.fromRGB(255, 255, 255),
    TargetPart = "Head", 
    AimKey = Enum.UserInputType.MouseButton2,
    AimDistance = 500,
    Smoothing = 2,
    -- ESP / Visuals
    Box = false,
    BoxMode = "2D",
    BoxStyle = "Cornered", 
    Skeleton = false,
    Tracers = false,
    Distance = false,
    Names = false,
    Health = false,
    LocalPlayer = false,
    VisualsNPCs = false,
    VisTeamCheck = false,
    ESPColor = Color3.fromRGB(235, 45, 62), -- cor global: aplica a todas as partes
    ESPBoxColor = Color3.fromRGB(235, 45, 62),
    ESPNameColor = Color3.fromRGB(235, 45, 62),
    ESPHealthColor = Color3.fromRGB(235, 45, 62),
    ESPSkeletonColor = Color3.fromRGB(235, 45, 62),
    ESPTracerColor = Color3.fromRGB(235, 45, 62),
    ESPDistanceColor = Color3.fromRGB(235, 45, 62),
    Thickness = 1,
    BoxThickness = 2,
    MaxDistance = 500,
    -- Exploits / Fly
    FlyEnabled = false,
    IsFlying = false,
    FlyMethod = "Classic", 
    FlySpeed = 20,
    FlyBoost = 350,
    FlyKey = Enum.KeyCode.CapsLock,
    FlyInvisible = false,
    -- Exploits / Freecam
    FreecamEnabled = false,
    IsFreecamming = false,
    FreecamSpeed = 20,
    FreecamKey = Enum.KeyCode.P,
    -- Players
    SelectedPlayer = nil,
    PuxarLoop = false,
    SpectateEnabled = false,
    SpectateDist = 15,
    SpectateRotation = 0,
    FollowPlayer = false,
    EatPlayer = false,
    -- Misc
    SpinbotEnabled = false,
    SpinbotSpeed = 50
}

local ESP_COLOR_FLAGS = {
    "ESPNameColor", "ESPHealthColor", "ESPSkeletonColor",
    "ESPTracerColor", "ESPDistanceColor", "ESPBoxColor",
}

local Cache = {}
local NPCCacheList = {}
local isAiming = false
local bodyVelocity, bodyGyro, flyConnection, freecamConnection
local isUnloaded = false
local Hub = nil
local RequestUnload = nil
local camRotX, camRotY = 0, 0

-- --- FUNÇÕES DE AUXÍLIO ---

local function IsVisible(part, character)
    if not part then return false end
    local char = player.Character
    if not char then return false end
    local origin = camera.CFrame.Position
    local direction = (part.Position - origin).Unit * (part.Position - origin).Magnitude
    local rayParams = RaycastParams.new()
    rayParams.FilterDescendantsInstances = {char, camera}
    rayParams.FilterType = Enum.RaycastFilterType.Exclude
    local result = workspace:Raycast(origin, direction, rayParams)
    return (result and result.Instance:IsDescendantOf(character)) or false
end

local function IsNPC(model)
    if not model:IsA("Model") then return false end
    if Players:GetPlayerFromCharacter(model) then return false end
    return model:FindFirstChildOfClass("Humanoid") and model:FindFirstChild("HumanoidRootPart")
end

task.spawn(function()
    while not isUnloaded do
        if Settings.AimbotNPCs or Settings.VisualsNPCs then
            local tempNPCs = {}
            for _, obj in pairs(workspace:GetChildren()) do
                if IsNPC(obj) then table.insert(tempNPCs, obj)
                elseif obj:IsA("Folder") or obj:IsA("Model") then
                    for _, sub in pairs(obj:GetChildren()) do
                        if IsNPC(sub) then table.insert(tempNPCs, sub) end
                    end
                end
            end
            NPCCacheList = tempNPCs
        else
            NPCCacheList = {}
        end
        task.wait(2)
    end
end)

local function GetValidTargets(includePlayers, includeNPCs, teamCheck)
    local targets = {}
    if includePlayers then
        for _, p in pairs(Players:GetPlayers()) do
            if p ~= player and p.Character then
                if teamCheck and p.Team ~= nil and p.Team == player.Team then continue end
                table.insert(targets, {Character = p.Character, Player = p})
            end
        end
    end
    if includeNPCs then
        for _, npc in pairs(NPCCacheList) do
            if npc and npc.Parent then table.insert(targets, {Character = npc, Player = nil}) end
        end
    end
    return targets
end

local function SaveConfig()
    local save = {}
    for k, v in pairs(Settings) do
        if typeof(v) == "Color3" then save[k] = {Type = "Color3", R = v.R, G = v.G, B = v.B}
        elseif typeof(v) == "EnumItem" then save[k] = {Type = "EnumItem", EnumType = tostring(v.EnumType), Name = v.Name}
        elseif type(v) ~= "userdata" and type(v) ~= "function" and type(v) ~= "table" then save[k] = v end
    end
    if writefile then
        local ok = pcall(function() writefile("XanaxHub_Config.json", HttpService:JSONEncode(save)) end)
        if Hub and Hub.Notify then Hub:Notify(ok and "Configuracoes salvas" or "Falha ao salvar", not ok) end
    elseif Hub and Hub.Notify then
        Hub:Notify("Seu ambiente nao permite salvar arquivos", true)
    end
end

local function LoadConfig()
    if isfile and isfile("XanaxHub_Config.json") then
        local s, data = pcall(function() return HttpService:JSONDecode(readfile("XanaxHub_Config.json")) end)
        if s and type(data) == "table" then
            for k, v in pairs(data) do
                if type(v) == "table" and v.Type == "Color3" then Settings[k] = Color3.new(v.R, v.G, v.B)
                elseif type(v) == "table" and v.Type == "EnumItem" then
                    pcall(function()
                        local enumName = tostring(v.EnumType):match("Enum%.(.+)") or tostring(v.EnumType)
                        Settings[k] = Enum[enumName][v.Name]
                    end)
                else Settings[k] = v end
            end
            if typeof(Settings.MenuToggleKey) ~= "EnumItem"
                or Settings.MenuToggleKey.EnumType ~= Enum.KeyCode then
                Settings.MenuToggleKey = Enum.KeyCode.RightShift
            end
            Settings.DockX = math.clamp(tonumber(Settings.DockX) or 0.025, 0, 1)
            Settings.DockY = math.clamp(tonumber(Settings.DockY) or 0.48, 0, 1)
            Settings.MenuWidth = math.clamp(tonumber(Settings.MenuWidth) or 950, 760, 1200)
            Settings.MenuHeight = math.clamp(tonumber(Settings.MenuHeight) or 520, 510, 780)
            Settings.MenuScale = math.clamp(tonumber(Settings.MenuScale) or 93, 75, 115)
            Settings.MenuOpacity = math.clamp(tonumber(Settings.MenuOpacity) or 75, 20, 100)
            -- Compatibilidade com configs V11: cada componente herda a antiga cor global.
            if typeof(Settings.ESPColor) ~= "Color3" then
                Settings.ESPColor = Color3.fromRGB(235, 45, 62)
            end
            for _, flag in ipairs(ESP_COLOR_FLAGS) do
                if data[flag] == nil or typeof(Settings[flag]) ~= "Color3" then
                    Settings[flag] = Settings.ESPColor
                end
            end
            if Hub and Hub.UpdateFlags then Hub:UpdateFlags(Settings) end
            if Hub and Hub.RefreshAppearance then Hub:RefreshAppearance() end
            if Hub and Hub.Notify then Hub:Notify("Configuracoes carregadas") end
        end
    elseif Hub and Hub.Notify then
        Hub:Notify("Nenhuma configuracao salva encontrada", true)
    end
end

-- ===============================================================
-- XANAX HUB 12.0 - UI NATIVA (SEM LOADSTRING / BIBLIOTECA EXTERNA)
-- Interface baseada em eventos; cursor sincronizado somente com o menu aberto.
-- ===============================================================
local THEME = {
    Background = Color3.fromRGB(0, 0, 0),
    Sidebar = Color3.fromRGB(4, 4, 4),
    Surface = Color3.fromRGB(10, 10, 10),
    SurfaceHover = Color3.fromRGB(16, 16, 16),
    Stroke = Color3.fromRGB(28, 28, 28),
    Text = Color3.fromRGB(255, 255, 255),
    Muted = Color3.fromRGB(165, 165, 165),
    Accent = Color3.fromRGB(210, 18, 32),
    Accent2 = Color3.fromRGB(75, 4, 12),
    Green = Color3.fromRGB(82, 204, 150),
    Red = Color3.fromRGB(212, 41, 55),
}

-- Interface 100% tipografica: sem emojis, glifos decorativos ou assets de icones.
-- Os unicos simbolos de acao sao os caracteres de texto X e -.

local HINTS = {
    MenuToggleKey = "Pressione a tecla escolhida para mostrar ou esconder o menu",
    MenuScale = "Ajuste a escala do menu em porcentagem",
    MenuOpacity = "Controle a opacidade do fundo sem apagar os textos",
    MenuWidth = "Altere a largura da janela em pixels",
    MenuHeight = "Altere a altura da janela em pixels",
    AimbotEnabled = "Ative o assistente de mira",
    ShowFOV = "Exibe o alcance de mira na tela",
    AimbotNPCs = "Inclui personagens controlados pelo jogo",
    TeamCheck = "Ignora jogadores da sua equipe",
    VisibleCheck = "Considera apenas alvos visiveis",
    AimKey = "Tecla para ativar enquanto pressionada",
    AimMethod = "Escolha como a mira sera controlada",
    Smoothing = "Intensidade da suavizacao",
    FOVRadius = "Tamanho da area circular de mira",
    AimDistance = "Alcance maximo do alvo",
    FOVColor = "Personalize a cor do circulo",
    Names = "Mostra o nome dos personagens",
    Health = "Mostra a barra de vida",
    Skeleton = "Desenha linhas entre as articulacoes",
    Tracers = "Mostra linhas de referencia",
    Distance = "Mostra a distancia do alvo",
    Box = "Mostra o contorno dos personagens",
    BoxMode = "Escolha entre caixas 2D e 3D",
    BoxStyle = "Estilo visual das caixas 2D",
    VisualsNPCs = "Inclui NPCs nos elementos visuais",
    VisTeamCheck = "Oculta personagens aliados",
    LocalPlayer = "Inclui seu proprio personagem",
    MaxDistance = "Distancia maxima dos elementos visuais",
    ESPColor = "Clique para escolher uma cor e aplicar a todos os elementos",
    FlyEnabled = "Permite ativar voo com uma tecla",
    FlyInvisible = "Oculta seu personagem durante o voo",
    FlyKey = "Atalho para iniciar ou parar o voo",
    FlyMethod = "Metodo de movimentacao",
    FlySpeed = "Velocidade de movimentacao",
    FreecamEnabled = "Libera a camera do personagem",
    FreecamKey = "Atalho da camera livre",
    FreecamSpeed = "Velocidade da camera livre",
    SpinbotEnabled = "Habilita a rotacao automatica",
    SpinbotSpeed = "Velocidade da rotacao",
    SpectateEnabled = "Acompanhe a camera do jogador",
    PuxarLoop = "Move o alvo para perto de voce",
    FollowPlayer = "Segue o jogador selecionado",
    EatPlayer = "Acompanha o jogador de perto",
}

local TAB_INFO = {
    Misc = {Title = "Configurações", Description = "Atalhos, aparência e gerenciamento"},
    Aimbot = {Title = "Aimbot", Description = "Mira, alcance e filtros de alvo"},
    Visuals = {Title = "Visuals", Description = "Informações e marcadores na tela"},
    Exploits = {Title = "Movement", Description = "Fly, freecam e movimentação"},
    Players = {Title = "Players", Description = "Ferramentas para interagir com jogadores"},
}

local function create(className, props)
    local object = Instance.new(className)
    -- Evita a traducao automatica de termos curtos e siglas pela localizacao do Roblox.
    if className == "TextLabel" or className == "TextButton" or className == "TextBox" then
        object.AutoLocalize = false
    end
    for property, value in pairs(props or {}) do
        if property ~= "Parent" then object[property] = value end
    end
    if props and props.Parent then object.Parent = props.Parent end
    return object
end

local function rounded(instance, size)
    create("UICorner", {CornerRadius = UDim.new(0, size or 10), Parent = instance})
    return instance
end

local function outline(instance, color, thickness)
    return create("UIStroke", {
        ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
        Color = color or THEME.Stroke,
        Thickness = thickness or 1,
        Transparency = 0.13,
        Parent = instance,
    })
end

local function animate(instance, props, duration)
    local info = TweenInfo.new(duration or 0.18, Enum.EasingStyle.Quart, Enum.EasingDirection.Out)
    local anim = TweenService:Create(instance, info, props)
    anim:Play()
    return anim
end

local function textLabel(parent, text, size, color, bold)
    return create("TextLabel", {
        Parent = parent,
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
        Text = tostring(text or ""),
        TextColor3 = color or THEME.Text,
        Font = bold and Enum.Font.GothamBold or Enum.Font.Gotham,
        TextSize = size or 13,
        TextXAlignment = Enum.TextXAlignment.Left,
        TextYAlignment = Enum.TextYAlignment.Center,
        TextTruncate = Enum.TextTruncate.AtEnd,
    })
end

local function createRow(tab, config, height)
    tab._order += 1
    local row = rounded(create("Frame", {
        Parent = tab._scroll,
        LayoutOrder = tab._order,
        Name = "Control_" .. tostring(config.Flag or config.Name or "Action"),
        Size = UDim2.new(1, -10, 0, height or 42),
        BackgroundColor3 = THEME.Surface,
        BorderSizePixel = 0,
        ClipsDescendants = true,
    }), 11)
    local border = outline(row)
    row.MouseEnter:Connect(function()
        animate(row, {BackgroundColor3 = THEME.SurfaceHover}, 0.16)
        animate(border, {Color = THEME.Stroke}, 0.16)
    end)
    row.MouseLeave:Connect(function()
        animate(row, {BackgroundColor3 = THEME.Surface}, 0.16)
        animate(border, {Color = THEME.Stroke}, 0.16)
    end)

    local name = textLabel(row, config.Name or "Controle", 12, THEME.Text, true)
    name.Position = UDim2.fromOffset(13, 5)
    name.Size = UDim2.new(1, -171, 0, 17)
    local hint = textLabel(row, config.Description or HINTS[config.Flag]
        or (config.Callback and not config.Flag and "Clique para executar a acao") or "", 9, THEME.Muted)
    hint.Position = UDim2.fromOffset(13, 23)
    hint.Size = UDim2.new(1, -171, 0, 12)

    table.insert(tab._items, {
        frame = row,
        label = string.lower(tostring(config.Name or "") .. " " .. tostring(config.Flag or "")),
        section = false,
    })
    return row
end

-- Seletor HSV grafico sem campo de texto: 24 cores, saturacao/brilho e matiz.
-- Os fundos internos sao opacos para manter o gradiente correto mesmo com o
-- restante do menu configurado com 75% de opacidade.
local PICKER_PRESETS = {
    Color3.fromRGB(255,255,255), Color3.fromRGB(220,220,220),
    Color3.fromRGB(149,157,169), Color3.fromRGB(62,66,75),
    Color3.fromRGB(15,15,15), Color3.fromRGB(237,37,61),
    Color3.fromRGB(168,12,38), Color3.fromRGB(255,116,102),
    Color3.fromRGB(255,160,55), Color3.fromRGB(247,209,57),
    Color3.fromRGB(182,112,52), Color3.fromRGB(245,191,151),
    Color3.fromRGB(95,209,115), Color3.fromRGB(45,188,133),
    Color3.fromRGB(20,142,92), Color3.fromRGB(145,217,66),
    Color3.fromRGB(54,199,214), Color3.fromRGB(47,133,231),
    Color3.fromRGB(36,80,174), Color3.fromRGB(31,45,104),
    Color3.fromRGB(139,94,231), Color3.fromRGB(202,80,218),
    Color3.fromRGB(236,83,158), Color3.fromRGB(126,65,91),
}

local function colorHex(c)
    return string.format("#%02X%02X%02X",
        math.floor(c.R * 255 + 0.5), math.floor(c.G * 255 + 0.5),
        math.floor(c.B * 255 + 0.5))
end

local function hsvPicker(parent, initial, callback, registerConnection)
    local panel = create("Frame", {
        Name = "HSVPicker", Parent = parent,
        Position = UDim2.fromOffset(15, 45),
        Size = UDim2.new(1, -30, 0, 223),
        BackgroundTransparency = 1, BorderSizePixel = 0,
        Visible = false,
    })
    local function solidFrame(props)
        local obj = create("Frame", props)
        obj:SetAttribute("ColorPickerSolid", true)
        obj.BackgroundTransparency = 0
        return obj
    end
    local h, sat, val = initial:ToHSV()
    local preview = rounded(solidFrame({
        Parent = panel, Position = UDim2.fromOffset(312, 79),
        Size = UDim2.fromOffset(65, 37),
        BackgroundColor3 = initial, BorderSizePixel = 0,
    }), 8)
    outline(preview, THEME.Stroke)
    local valueHex = textLabel(panel, colorHex(initial), 13, THEME.Text, true)
    valueHex.Position = UDim2.fromOffset(312, 120)
    valueHex.Size = UDim2.fromOffset(165, 21)
    local valueRGB = textLabel(panel, "", 10, THEME.Muted)
    valueRGB.Position = UDim2.fromOffset(312, 143)
    valueRGB.Size = UDim2.fromOffset(185, 18)
    local hint = textLabel(panel, "ARRASTE PARA ESCOLHER", 9, THEME.Muted, true)
    hint.Position = UDim2.fromOffset(312, 166)
    hint.Size = UDim2.fromOffset(180, 18)

    local sv = solidFrame({
        Name = "SaturationValue", Parent = panel,
        Position = UDim2.fromOffset(1, 75),
        Size = UDim2.fromOffset(258, 128),
        BackgroundColor3 = Color3.fromHSV(h, 1, 1), BorderSizePixel = 0,
        ClipsDescendants = true,
    })
    rounded(sv, 7)
    local white = solidFrame({
        Parent = sv, Size = UDim2.fromScale(1, 1),
        BackgroundColor3 = Color3.new(1, 1, 1), BorderSizePixel = 0,
    })
    create("UIGradient", {
        Parent = white,
        Transparency = NumberSequence.new({
            NumberSequenceKeypoint.new(0, 0),
            NumberSequenceKeypoint.new(1, 1),
        }),
    })
    local black = solidFrame({
        Parent = sv, Size = UDim2.fromScale(1, 1),
        BackgroundColor3 = Color3.new(0, 0, 0), BorderSizePixel = 0,
    })
    create("UIGradient", {
        Parent = black, Rotation = 90,
        Transparency = NumberSequence.new({
            NumberSequenceKeypoint.new(0, 1),
            NumberSequenceKeypoint.new(1, 0),
        }),
    })
    local svCursor = solidFrame({
        Parent = sv, AnchorPoint = Vector2.new(0.5, 0.5),
        Position = UDim2.fromScale(sat, 1 - val),
        Size = UDim2.fromOffset(12, 12),
        BackgroundColor3 = Color3.new(1, 1, 1), BorderSizePixel = 0,
        ZIndex = 5,
    })
    rounded(svCursor, 8)
    outline(svCursor, Color3.fromRGB(25,25,25), 1.5)
    -- A cor de base precisa ser BRANCA: o UIGradient multiplica a cor
    -- da sequencia por BackgroundColor3. Fundo vermelho apagava G/B e
    -- deixava a barra preta em grande parte do percurso.
    local hue = solidFrame({
        Parent = panel, Position = UDim2.fromOffset(270, 75),
        Size = UDim2.fromOffset(22, 128),
        BackgroundColor3 = Color3.new(1, 1, 1), BorderSizePixel = 0,
        ClipsDescendants = true,
    })
    rounded(hue, 5)
    -- 6 transicoes com dois pontos cada: evita as anomalias de renderizacao
    -- de um UIGradient longo e preserva a relacao matiz <-> posicao (0 a 1).
    for segment = 0, 5 do
        local band = solidFrame({
            Name = "HueBand_" .. tostring(segment + 1),
            Parent = hue,
            Position = UDim2.fromScale(0, segment / 6),
            Size = UDim2.new(1, 0, 1 / 6, 1),
            BackgroundColor3 = Color3.new(1, 1, 1),
            BorderSizePixel = 0,
            ZIndex = 2,
        })
        create("UIGradient", {
            Parent = band,
            Rotation = 90,
            Color = ColorSequence.new(
                Color3.fromHSV(segment / 6, 1, 1),
                Color3.fromHSV((segment + 1) / 6, 1, 1)
            ),
        })
    end
    local hueCursor = solidFrame({
        Parent = hue, AnchorPoint = Vector2.new(0.5, 0.5),
        Position = UDim2.fromScale(0.5, h),
        Size = UDim2.new(1, -2, 0, 3),
        BackgroundColor3 = Color3.new(1, 1, 1), BorderSizePixel = 0,
        ZIndex = 6,
    })

    local function renderCurrent()
        local color = Color3.fromHSV(h, sat, val)
        sv.BackgroundColor3 = Color3.fromHSV(h, 1, 1)
        svCursor.Position = UDim2.fromScale(sat, 1 - val)
        hueCursor.Position = UDim2.fromScale(0.5, h)
        preview.BackgroundColor3 = color
        valueHex.Text = colorHex(color)
        valueRGB.Text = string.format("RGB  %d  %d  %d",
            math.floor(color.R * 255 + 0.5), math.floor(color.G * 255 + 0.5),
            math.floor(color.B * 255 + 0.5))
    end
    local function set(color)
        if typeof(color) ~= "Color3" then return end
        h, sat, val = color:ToHSV()
        renderCurrent()
    end
    local function fire()
        local color = Color3.fromHSV(h, sat, val)
        renderCurrent()
        callback(color)
    end

    -- Paleta 12 x 2; as cores sao aplicadas imediatamente.
    for i, color in ipairs(PICKER_PRESETS) do
        local col, line = (i - 1) % 12, math.floor((i - 1) / 12)
        local swatch = rounded(create("TextButton", {
            Parent = panel,
            Position = UDim2.fromOffset(1 + col * 31, 3 + line * 31),
            Size = UDim2.fromOffset(25, 25),
            BackgroundColor3 = color,
            Text = "", AutoButtonColor = false, BorderSizePixel = 0,
        }), 6)
        swatch:SetAttribute("ColorPickerSolid", true)
        swatch.BackgroundTransparency = 0
        outline(swatch, THEME.Stroke, 1)
        swatch.MouseButton1Click:Connect(function()
            set(color)
            callback(color)
        end)
    end

    -- Camadas de clique transparentes ficam por cima do gradiente e cursores.
    local svHit = create("TextButton", {
        Parent = sv, BackgroundTransparency = 1,
        Size = UDim2.fromScale(1, 1), Text = "", ZIndex = 7,
        AutoButtonColor = false,
    })
    local hueHit = create("TextButton", {
        Parent = hue, BackgroundTransparency = 1,
        Size = UDim2.fromScale(1, 1), Text = "", ZIndex = 7,
        AutoButtonColor = false,
    })
    local active = nil
    local pointer = nil
    local function atPosition(inputPos, region)
        if region == "sv" then
            sat = math.clamp((inputPos.X - sv.AbsolutePosition.X) / math.max(1, sv.AbsoluteSize.X), 0, 1)
            val = 1 - math.clamp((inputPos.Y - sv.AbsolutePosition.Y) / math.max(1, sv.AbsoluteSize.Y), 0, 1)
        else
            h = math.clamp((inputPos.Y - hue.AbsolutePosition.Y) / math.max(1, hue.AbsoluteSize.Y), 0, 1)
        end
        fire()
    end
    local function begin(input, region)
        if input.UserInputType ~= Enum.UserInputType.MouseButton1 and input.UserInputType ~= Enum.UserInputType.Touch then return end
        active = region
        pointer = input.UserInputType == Enum.UserInputType.Touch and input or nil
        atPosition(input.Position, region)
    end
    svHit.InputBegan:Connect(function(input) begin(input, "sv") end)
    hueHit.InputBegan:Connect(function(input) begin(input, "hue") end)
    registerConnection(UserInputService.InputChanged:Connect(function(input)
        if not active or not panel.Visible then return end
        if (pointer and input == pointer) or (not pointer and input.UserInputType == Enum.UserInputType.MouseMovement) then
            atPosition(input.Position, active)
        end
    end))
    registerConnection(UserInputService.InputEnded:Connect(function(input)
        if not active then return end
        if (pointer and input == pointer) or (not pointer and input.UserInputType == Enum.UserInputType.MouseButton1) then
            active = nil
            pointer = nil
        end
    end))
    renderCurrent()
    return {Frame = panel, Set = set}
end

local UI = {_controls = {}, _connections = {}, _captureBind = false}
function UI:_track(conn)
    table.insert(self._connections, conn)
    return conn
end
function UI:UpdateFlags(values)
    for flag, setter in pairs(self._controls) do
        if values[flag] ~= nil then setter(values[flag], false) end
    end
end
function UI:Notify(message, errorTone)
    if not self._gui or self._destroyed then return end
    local toast = rounded(create("TextLabel", {
        Parent = self._gui,
        AnchorPoint = Vector2.new(1, 1),
        Position = UDim2.new(1, -20, 1, -20),
        Size = UDim2.fromOffset(280, 43),
        BackgroundColor3 = errorTone and THEME.Red or THEME.Surface,
        BorderSizePixel = 0,
        Text = "  " .. tostring(message),
        TextColor3 = THEME.Text,
        TextSize = 12,
        Font = Enum.Font.GothamBold,
        TextXAlignment = Enum.TextXAlignment.Left,
    }), 10)
    outline(toast, errorTone and THEME.Red or THEME.Accent)
    task.delay(2.5, function()
        if not toast.Parent then return end
        animate(toast, {BackgroundTransparency = 1, TextTransparency = 1}, 0.3)
        task.delay(0.35, function() if toast.Parent then toast:Destroy() end end)
    end)
end
function UI:Destroy()
    if self._destroyed then return end
    self._destroyed = true
    if self._releaseMenuMouse then
        self._releaseMenuMouse()
        self._releaseMenuMouse = nil
    end
    for _, conn in ipairs(self._connections) do
        if conn and conn.Connected then conn:Disconnect() end
    end
    table.clear(self._connections)
    if self._gui then self._gui:Destroy() end
end

function UI:CreateWindow(config)
    local parent = player:WaitForChild("PlayerGui")
    local previous = parent:FindFirstChild("XanaxHub_V2")
    if previous then previous:Destroy() end

    local screen = create("ScreenGui", {
        Name = "XanaxHub_V2",
        Parent = parent,
        ResetOnSpawn = false,
        IgnoreGuiInset = true,
        ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
        DisplayOrder = 999,
    })
    self._gui = screen

    local main = rounded(create("Frame", {
        Name = "Main",
        Parent = screen,
        Size = UDim2.fromOffset(Settings.MenuWidth, Settings.MenuHeight),
        AnchorPoint = Vector2.new(0.5, 0.5),
        Position = UDim2.fromScale(0.5, 0.5),
        BackgroundColor3 = THEME.Background,
        BorderSizePixel = 0,
        ClipsDescendants = true,
    }), 18)
    main.Active = true
    outline(main, THEME.Stroke, 1.2)
    local scale = create("UIScale", {Parent = main, Scale = 1})

    -- Opacidade visual uniforme: somente a janela principal aplica
    -- transparencia ao fundo. Aplicar 75% a cada card separadamente
    -- escurecia as areas sobrepostas (efeito de dupla camada).
    -- Cards e sidebar neutros ficam transparentes, preservando contornos,
    -- textos brancos e detalhes vermelhos, inclusive quando sao animados.
    local originalBackground = setmetatable({}, {__mode = "k"})
    local registeredBackground = setmetatable({}, {__mode = "k"})

    local function isNeutral(color)
        return math.abs(color.R - color.G) < 0.055
            and math.abs(color.G - color.B) < 0.055
            and math.max(color.R, color.G, color.B) < 0.25
    end

    local function isDivider(object)
        if not object:IsA("Frame") then return false end
        local size = object.Size
        return (size.X.Scale == 0 and size.X.Offset > 0 and size.X.Offset <= 3)
            or (size.Y.Scale == 0 and size.Y.Offset > 0 and size.Y.Offset <= 3)
    end

    local function applyOpacityTo(object)
        if not object:IsA("GuiObject") then return end
        if object == main then
            main.BackgroundTransparency = 1 - math.clamp(tonumber(Settings.MenuOpacity) or 75, 20, 100) / 100
            return
        end
        local original = originalBackground[object]
        if original == nil then
            original = object.BackgroundTransparency
            originalBackground[object] = original
        end
        if object:GetAttribute("ColorPickerSolid") then
            object.BackgroundTransparency = original
        elseif original >= 1 then
            object.BackgroundTransparency = 1
        elseif isDivider(object) or not isNeutral(object.BackgroundColor3) then
            -- Mantem os acentos, os controles e as linhas de separacao nitidos.
            object.BackgroundTransparency = original
        else
            -- Sem fundo extra sobre o preto da janela; opacidade identica.
            object.BackgroundTransparency = 1
        end
    end

    local function registerBackground(object)
        if not object:IsA("GuiObject") or registeredBackground[object] then return end
        registeredBackground[object] = true
        applyOpacityTo(object)
        if object ~= main then
            self:_track(object:GetPropertyChangedSignal("BackgroundColor3"):Connect(function()
                if not self._destroyed then applyOpacityTo(object) end
            end))
        end
    end

    local function refreshOpacity()
        applyOpacityTo(main)
        for _, object in ipairs(main:GetDescendants()) do
            registerBackground(object)
            applyOpacityTo(object)
        end
    end
    self:_track(main.DescendantAdded:Connect(registerBackground))
    refreshOpacity()

    -- Miniatura simples: fundo preto e apenas um X branco, sem adornos.
    local dock = rounded(create("TextButton", {
        Name = "FloatingRestore",
        Parent = screen,
        AnchorPoint = Vector2.new(0, 0),
        Position = UDim2.fromOffset(14, 200),
        Size = UDim2.fromOffset(48, 48),
        BackgroundColor3 = Color3.fromRGB(0, 0, 0),
        BorderSizePixel = 0,
        Text = "X",
        TextSize = 22,
        Font = Enum.Font.GothamBold,
        TextColor3 = Color3.fromRGB(255, 255, 255),
        AutoButtonColor = false,
        Visible = false,
        Active = true,
        ZIndex = 10,
    }), 12)

    -- Salva a posicao proporcional para o botao nao saltar em resolucoes diferentes.
    local function setDockFromSettings()
        local view = workspace.CurrentCamera and workspace.CurrentCamera.ViewportSize or Vector2.new(1280, 720)
        local margin, side = 8, 48
        local usableX = math.max(0, view.X - side - margin * 2)
        local usableY = math.max(0, view.Y - side - margin * 2)
        local x = margin + usableX * math.clamp(tonumber(Settings.DockX) or 0.025, 0, 1)
        local y = margin + usableY * math.clamp(tonumber(Settings.DockY) or 0.48, 0, 1)
        dock.Position = UDim2.fromOffset(x, y)
    end
    setDockFromSettings()

    local dockDragging = false
    local dockMoved = false
    local dockPointer = nil
    local dockStartPointer = nil
    local dockStartPixel = nil
    dock.InputBegan:Connect(function(input)
        local kind = input.UserInputType
        if kind ~= Enum.UserInputType.MouseButton1 and kind ~= Enum.UserInputType.Touch then return end
        dockDragging, dockMoved = true, false
        dockPointer = kind == Enum.UserInputType.Touch and input or nil
        dockStartPointer = Vector2.new(input.Position.X, input.Position.Y)
        -- Usa a posicao que NOS definimos (escala 0 + offset), nunca AbsolutePosition.
        -- AbsolutePosition pode incluir insets de UI e causa o "pulo" no inicio.
        dockStartPixel = Vector2.new(dock.Position.X.Offset, dock.Position.Y.Offset)
    end)
    self:_track(UserInputService.InputChanged:Connect(function(input)
        if not dockDragging or not dockStartPointer then return end
        local kind = input.UserInputType
        if kind ~= Enum.UserInputType.MouseMovement and input ~= dockPointer then return end
        -- Como inicio e movimento usam as mesmas coordenadas do ponteiro,
        -- o deslocamento parte de zero e conserva o ponto onde foi clicado.
        local delta = Vector2.new(input.Position.X, input.Position.Y) - dockStartPointer
        if delta.Magnitude > 5 then dockMoved = true end
        if not dockMoved then return end
        local view = workspace.CurrentCamera and workspace.CurrentCamera.ViewportSize or Vector2.new(1280, 720)
        local margin, side = 8, 48
        local usableX = math.max(0, view.X - side - margin * 2)
        local usableY = math.max(0, view.Y - side - margin * 2)
        local x = math.clamp(dockStartPixel.X + delta.X, margin, margin + usableX)
        local y = math.clamp(dockStartPixel.Y + delta.Y, margin, margin + usableY)
        dock.Position = UDim2.fromOffset(x, y)
        Settings.DockX = usableX > 0 and (x - margin) / usableX or 0
        Settings.DockY = usableY > 0 and (y - margin) / usableY or 0
    end))

    -- A largura e a altura mudam a area real de conteudo; a escala so altera
    -- o zoom. O limite pelo viewport evita que a janela saia da tela.
    local function updateScale()
        local width = math.clamp(tonumber(Settings.MenuWidth) or 950, 760, 1200)
        local height = math.clamp(tonumber(Settings.MenuHeight) or 520, 510, 780)
        main.Size = UDim2.fromOffset(width, height)
        local view = workspace.CurrentCamera and workspace.CurrentCamera.ViewportSize
        local preferred = math.clamp(tonumber(Settings.MenuScale) or 93, 75, 115) / 100
        if view then
            scale.Scale = math.max(0.25, math.min(preferred,
                (view.X - 28) / width, (view.Y - 28) / height))
            if not dockDragging then setDockFromSettings() end
        else
            scale.Scale = preferred
        end
    end
    updateScale()
    if workspace.CurrentCamera then
        self:_track(workspace.CurrentCamera:GetPropertyChangedSignal("ViewportSize"):Connect(updateScale))
    end

    -- Controle do cursor da interface, independente da tecla ESC.
    -- Nao altera CameraMode nem CameraType: preserva a perspectiva do jogo.
    local cursorStep = "XanaxHub_MenuCursor_" .. HttpService:GenerateGUID(false)
    local cursorState = nil

    local function updateMenuCursor()
        if not cursorState or self._destroyed or not main.Visible
            or not screen.Enabled or GuiService.MenuIsOpen then
            return
        end
        if UserInputService.MouseBehavior ~= Enum.MouseBehavior.Default then
            UserInputService.MouseBehavior = Enum.MouseBehavior.Default
        end
        if not UserInputService.MouseIconEnabled then
            UserInputService.MouseIconEnabled = true
        end
        -- O delta da camera fica zerado sem impedir a movimentacao do cursor.
        if UserInputService.MouseDeltaSensitivity ~= 0 then
            UserInputService.MouseDeltaSensitivity = 0
        end
    end

    local function releaseMenuMouse()
        if not cursorState then return end
        local saved = cursorState
        cursorState = nil
        RunService:UnbindFromRenderStep(cursorStep)
        UserInputService.MouseDeltaSensitivity = saved.Sensitivity
        UserInputService.MouseIconEnabled = saved.Icon
        UserInputService.MouseBehavior = saved.Behavior
    end

    local function captureMenuMouse()
        if cursorState or self._destroyed or not screen.Enabled
            or not main.Visible or GuiService.MenuIsOpen then
            return
        end
        cursorState = {
            Behavior = UserInputService.MouseBehavior,
            Icon = UserInputService.MouseIconEnabled,
            Sensitivity = UserInputService.MouseDeltaSensitivity,
        }
        updateMenuCursor()
        -- Executa apos o controlador de camera padrao, apenas com o painel aberto.
        RunService:BindToRenderStep(
            cursorStep, Enum.RenderPriority.Last.Value, updateMenuCursor
        )
    end

    local function syncMenuMouse()
        if main.Visible and screen.Enabled and not GuiService.MenuIsOpen then
            captureMenuMouse()
        else
            releaseMenuMouse()
        end
    end

    self._releaseMenuMouse = releaseMenuMouse
    self:_track(main:GetPropertyChangedSignal("Visible"):Connect(syncMenuMouse))
    self:_track(screen:GetPropertyChangedSignal("Enabled"):Connect(syncMenuMouse))
    self:_track(GuiService:GetPropertyChangedSignal("MenuIsOpen"):Connect(syncMenuMouse))
    self:_track(screen.Destroying:Connect(releaseMenuMouse))

    local function setVisible(visible)
        if self._destroyed then return end
        main.Visible = visible
        dock.Visible = (not visible) and (not Settings.HideDockOnMinimize)
        syncMenuMouse()
    end
    syncMenuMouse()
    self:_track(UserInputService.InputEnded:Connect(function(input)
        if not dockDragging then return end
        if input.UserInputType ~= Enum.UserInputType.MouseButton1 and input ~= dockPointer then return end
        local shouldRestore = not dockMoved
        dockDragging = false
        dockPointer = nil
        dockStartPointer = nil
        dockStartPixel = nil
        if shouldRestore then setVisible(true) end
    end))
    -- Shift direito por padrao. O atalho pode ser alterado na PRIMEIRA opcao das Configuracoes.
    self:_track(UserInputService.InputBegan:Connect(function(input)
        if self._captureBind or UserInputService:GetFocusedTextBox() then return end
        if input.KeyCode == Settings.MenuToggleKey then
            setVisible(not main.Visible)
        end
    end))

    local sidebar = create("Frame", {
        Parent = main,
        Size = UDim2.new(0, 200, 1, 0),
        BackgroundColor3 = THEME.Sidebar,
        BorderSizePixel = 0,
    })
    create("Frame", {
        Parent = sidebar,
        Position = UDim2.new(1, -1, 0, 0),
        Size = UDim2.new(0, 1, 1, 0),
        BorderSizePixel = 0,
        BackgroundColor3 = THEME.Stroke,
        BackgroundTransparency = 0.5,
    })
    local brandMark = rounded(create("Frame", {
        Parent = sidebar,
        Position = UDim2.fromOffset(18, 23),
        Size = UDim2.fromOffset(43, 43),
        BackgroundColor3 = THEME.Accent,
        BorderSizePixel = 0,
    }), 12)
    create("UIGradient", {
        Parent = brandMark,
        Rotation = 45,
        Color = ColorSequence.new(THEME.Accent, THEME.Accent2),
    })
    local logo = textLabel(brandMark, "X", 23, Color3.new(1,1,1), true)
    logo.Size = UDim2.fromScale(1, 1)
    logo.TextXAlignment = Enum.TextXAlignment.Center
    local brand = textLabel(sidebar, "XANAX", 17, THEME.Text, true)
    brand.Position = UDim2.fromOffset(71, 22)
    brand.Size = UDim2.fromOffset(120, 28)
    local brandSub = textLabel(sidebar, "HUB  /  REDLINE", 10, THEME.Muted, true)
    brandSub.Position = UDim2.fromOffset(72, 49)
    brandSub.Size = UDim2.fromOffset(110, 16)
    create("Frame", {
        Parent = sidebar,
        Position = UDim2.fromOffset(18, 90),
        Size = UDim2.new(1, -36, 0, 1),
        BackgroundColor3 = THEME.Stroke,
        BackgroundTransparency = 0.3,
        BorderSizePixel = 0,
    })

    local navHeader = textLabel(sidebar, "MENU  /  NAVEGACAO", 10, THEME.Muted, true)
    navHeader.Position = UDim2.fromOffset(22, 107)
    navHeader.Size = UDim2.fromOffset(155, 20)
    local nav = create("Frame", {
        Parent = sidebar,
        BackgroundTransparency = 1,
        Position = UDim2.fromOffset(13, 137),
        Size = UDim2.new(1, -26, 0, 285),
    })
    create("UIListLayout", {
        Parent = nav,
        SortOrder = Enum.SortOrder.LayoutOrder,
        Padding = UDim.new(0, 8),
    })
    function self:RefreshAppearance()
        updateScale()
        if not dockDragging then setDockFromSettings() end
        refreshOpacity()
        if not main.Visible then
            dock.Visible = not Settings.HideDockOnMinimize
        end
    end

    local title = textLabel(main, "Configurações", 23, THEME.Text, true)
    title.Position = UDim2.fromOffset(223, 21)
    title.Size = UDim2.fromOffset(365, 34)
    local subtitle = textLabel(main, "Atalhos e preferências da interface", 12, THEME.Muted)
    subtitle.Position = UDim2.fromOffset(224, 58)
    subtitle.Size = UDim2.fromOffset(311, 19)

    local minBtn = rounded(create("TextButton", {
        Parent = main,
        Position = UDim2.new(1, -79, 0, 18),
        Size = UDim2.fromOffset(28, 28),
        BackgroundColor3 = THEME.Surface,
        Text = "-",
        TextSize = 17,
        TextColor3 = THEME.Muted,
        Font = Enum.Font.GothamBold,
        AutoButtonColor = false,
    }), 8)
    local closeBtn = rounded(create("TextButton", {
        Parent = main,
        Position = UDim2.new(1, -41, 0, 18),
        Size = UDim2.fromOffset(28, 28),
        Modal = true,
        BackgroundColor3 = THEME.Surface,
        Text = "X",
        TextSize = 17,
        TextColor3 = THEME.Muted,
        Font = Enum.Font.GothamBold,
        AutoButtonColor = false,
    }), 8)
    minBtn.MouseButton1Click:Connect(function() setVisible(false) end)
    closeBtn.MouseButton1Click:Connect(function()
        if RequestUnload then
            RequestUnload()
        else
            setVisible(false)
            self:Destroy()
        end
    end)
    minBtn.MouseEnter:Connect(function() animate(minBtn, {BackgroundColor3 = THEME.SurfaceHover, TextColor3 = THEME.Text}) end)
    minBtn.MouseLeave:Connect(function() animate(minBtn, {BackgroundColor3 = THEME.Surface, TextColor3 = THEME.Muted}) end)
    closeBtn.MouseEnter:Connect(function() animate(closeBtn, {BackgroundColor3 = THEME.Red, TextColor3 = THEME.Text}) end)
    closeBtn.MouseLeave:Connect(function() animate(closeBtn, {BackgroundColor3 = THEME.Surface, TextColor3 = THEME.Muted}) end)

    local searchHolder = rounded(create("Frame", {
        Parent = main,
        Position = UDim2.new(1, -259, 0, 74),
        Size = UDim2.fromOffset(245, 30),
        BackgroundColor3 = THEME.Surface,
        BorderSizePixel = 0,
    }), 9)
    outline(searchHolder)
    local search = create("TextBox", {
        Parent = searchHolder,
        BackgroundTransparency = 1,
        Position = UDim2.fromOffset(12, 1),
        Size = UDim2.new(1, -24, 1, -2),
        Text = "",
        PlaceholderText = "Buscar função...",
        PlaceholderColor3 = THEME.Muted,
        TextColor3 = THEME.Text,
        TextXAlignment = Enum.TextXAlignment.Left,
        TextSize = 11,
        Font = Enum.Font.Gotham,
        ClearTextOnFocus = false,
    })
    create("Frame", {
        Parent = main,
        Position = UDim2.fromOffset(201, 113),
        Size = UDim2.new(1, -201, 0, 1),
        BackgroundColor3 = THEME.Stroke,
        BackgroundTransparency = 0.45,
        BorderSizePixel = 0,
    })
    local helpFooter = textLabel(main, "XANAX HUB / BLACK & RED EDITION", 10, THEME.Muted)
    helpFooter.Position = UDim2.new(0, 224, 1, -31)
    helpFooter.Size = UDim2.fromOffset(370, 18)
    local footerVersion = textLabel(main, "v12.1 - LUAU", 10, THEME.Muted)
    footerVersion.Position = UDim2.new(1, -130, 1, -31)
    footerVersion.Size = UDim2.fromOffset(113, 18)
    footerVersion.TextXAlignment = Enum.TextXAlignment.Right

    -- Arrastar apenas pela area vazia do topo. Nenhum loop de renderizacao.
    local dragging, dragStart, startPos = false, nil, nil
    local dragZone = create("TextButton", {
        Parent = main,
        Position = UDim2.fromOffset(202, 0),
        Size = UDim2.new(1, -293, 0, 57),
        BackgroundTransparency = 1,
        Text = "",
        AutoButtonColor = false,
    })
    dragZone.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = true
            dragStart = input.Position
            startPos = main.Position
        end
    end)
    self:_track(UserInputService.InputChanged:Connect(function(input)
        if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
            local delta = input.Position - dragStart
            main.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X,
                startPos.Y.Scale, startPos.Y.Offset + delta.Y)
        end
    end))
    self:_track(UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then dragging = false end
    end))

    local window = {_tabs = {}, _active = nil, _expanded = nil}

    local function updateFilter(tab)
        if not tab then return end
        local query = string.lower(search.Text):match("^%s*(.-)%s*$")
        for _, item in ipairs(tab._items) do
            item.frame.Visible = query == "" or (not item.section and item.label:find(query, 1, true) ~= nil)
        end
    end
    local function showTab(tab)
        if window._expanded then window._expanded(false) end
        window._expanded = nil
        for _, candidate in ipairs(window._tabs) do
            local active = candidate == tab
            candidate._scroll.Visible = active
            animate(candidate._button, {BackgroundColor3 = active and THEME.Surface or THEME.Sidebar}, 0.15)
            animate(candidate._caption, {TextColor3 = active and THEME.Text or THEME.Muted}, 0.15)
            candidate._rail.Visible = active
        end
        window._active = tab
        title.Text = tab._info.Title
        subtitle.Text = tab._info.Description
        search.Text = ""
        updateFilter(tab)
    end
    search:GetPropertyChangedSignal("Text"):Connect(function()
        updateFilter(window._active)
    end)

    function window:CreateTab(name)
        local info = TAB_INFO[name] or {Title = name, Description = "Configure suas preferencias"}
        local button = rounded(create("TextButton", {
            Parent = nav,
            LayoutOrder = #self._tabs + 1,
            Size = UDim2.new(1, 0, 0, 48),
            BackgroundColor3 = THEME.Sidebar,
            Text = "",
            AutoButtonColor = false,
            BorderSizePixel = 0,
        }), 11)
        local rail = rounded(create("Frame", {
            Parent = button,
            Visible = false,
            Position = UDim2.fromOffset(0, 12),
            Size = UDim2.fromOffset(3, 24),
            BackgroundColor3 = THEME.Accent,
            BorderSizePixel = 0,
        }), 3)
        local caption = textLabel(button, info.Title, 12, THEME.Muted, true)
        caption.Position = UDim2.fromOffset(19, 7)
        caption.Size = UDim2.new(1, -28, 0, 34)
        local scrolling = create("ScrollingFrame", {
            Name = "Page_" .. tostring(name),
            Parent = main,
            Visible = false,
            Position = UDim2.fromOffset(218, 123),
            Size = UDim2.new(1, -229, 1, -161),
            BackgroundTransparency = 1,
            BorderSizePixel = 0,
            ScrollBarThickness = 3,
            ScrollBarImageColor3 = THEME.Accent,
            CanvasSize = UDim2.fromOffset(0, 0),
            AutomaticCanvasSize = Enum.AutomaticSize.Y,
            ScrollingDirection = Enum.ScrollingDirection.Y,
        })
        create("UIPadding", {
            Parent = scrolling,
            PaddingTop = UDim.new(0, 2),
            PaddingBottom = UDim.new(0, 6),
            PaddingLeft = UDim.new(0, 2),
            PaddingRight = UDim.new(0, 1),
        })
        create("UIListLayout", {
            Parent = scrolling,
            SortOrder = Enum.SortOrder.LayoutOrder,
            Padding = UDim.new(0, 5),
        })
        local tab = {_scroll = scrolling, _button = button, _caption = caption,
            _rail = rail, _info = info, _items = {}, _order = 0}
        button.MouseEnter:Connect(function()
            if window._active ~= tab then animate(button, {BackgroundColor3 = THEME.Surface}, 0.13) end
        end)
        button.MouseLeave:Connect(function()
            if window._active ~= tab then animate(button, {BackgroundColor3 = THEME.Sidebar}, 0.13) end
        end)
        button.MouseButton1Click:Connect(function() showTab(tab) end)

        function tab:CreateLabel(label)
            self._order += 1
            local holder = create("Frame", {
                Parent = self._scroll,
                LayoutOrder = self._order,
                BackgroundTransparency = 1,
                Size = UDim2.new(1, -10, 0, 23),
            })
            local line = rounded(create("Frame", {
                Parent = holder, Position = UDim2.fromOffset(6, 7),
                Size = UDim2.fromOffset(3, 11),
                BackgroundColor3 = THEME.Accent, BorderSizePixel = 0,
            }), 2)
            local header = textLabel(holder, string.upper(label), 10, THEME.Accent, true)
            header.Position = UDim2.fromOffset(17, 3)
            header.Size = UDim2.new(1, -25, 0, 18)
            table.insert(self._items, {frame = holder, label = "", section = true})
            return holder
        end

        function tab:CreateToggle(opts)
            local row = createRow(self, opts, 42)
            local track = rounded(create("Frame", {
                Parent = row,
                Position = UDim2.new(1, -60, 0, 10),
                Size = UDim2.fromOffset(42, 22),
                BackgroundColor3 = THEME.Stroke,
                BorderSizePixel = 0,
            }), 13)
            outline(track, THEME.Stroke, 1)
            local knob = rounded(create("Frame", {
                Parent = track,
                Position = UDim2.fromOffset(3, 3),
                Size = UDim2.fromOffset(16, 16),
                BackgroundColor3 = THEME.Text,
                BorderSizePixel = 0,
            }), 10)
            local btn = create("TextButton", {
                Parent = row,
                BackgroundTransparency = 1,
                Size = UDim2.new(1, 0, 0, 42),
                Text = "",
                AutoButtonColor = false,
            })
            local current = false
            local function set(value, fire)
                local nextValue = value == true
                local changed = nextValue ~= current
                current = nextValue
                animate(track, {BackgroundColor3 = current and THEME.Accent or THEME.Stroke}, 0.18)
                animate(knob, {Position = UDim2.fromOffset(current and 23 or 3, 3)}, 0.18)
                if fire and changed and opts.Callback then opts.Callback(current) end
            end
            btn.MouseButton1Click:Connect(function() set(not current, true) end)
            set(opts.Default == true, false)
            if opts.Flag then UI._controls[opts.Flag] = set end

            if opts.ColorFlag then
                -- Botao direito abre a cor particular sem alternar a funcao.
                local colorFlag = opts.ColorFlag
                local color = opts.ColorDefault or Settings[colorFlag] or Settings.ESPColor
                local colorSample = rounded(create("Frame", {
                    Parent = row,
                    Position = UDim2.new(1, -85, 0, 15),
                    Size = UDim2.fromOffset(12, 12),
                    BackgroundColor3 = color,
                    BorderSizePixel = 0,
                }), 4)
                colorSample:SetAttribute("ColorPickerSolid", true)
                colorSample.BackgroundTransparency = 0
                outline(colorSample, THEME.Stroke)
                local picker = nil
                local open = false
                local function setColor(c, fire)
                    if typeof(c) ~= "Color3" then return end
                    color = c
                    colorSample.BackgroundColor3 = c
                    if picker then picker.Set(c) end
                    if fire then Settings[colorFlag] = c end
                end
                local function setOpen(state)
                    open = state
                    if state and not picker then
                        picker = hsvPicker(row, color, function(c) setColor(c, true) end,
                            function(conn) UI:_track(conn) end)
                    end
                    if picker then picker.Frame.Visible = state end
                    animate(row, {Size = UDim2.new(1, -10, 0, state and 281 or 42)}, 0.17)
                    if not state and window._expanded == setOpen then window._expanded = nil end
                end
                btn.MouseButton2Click:Connect(function()
                    if not open and window._expanded and window._expanded ~= setOpen then window._expanded(false) end
                    if not open then window._expanded = setOpen end
                    setOpen(not open)
                end)
                UI._controls[colorFlag] = setColor
                setColor(color, false)
            end
            return {Set = set}
        end

        function tab:CreateButton(opts)
            local row = createRow(self, opts, 42)
            local lowerName = (opts.Name or ""):lower()
            local destructive = lowerName:find("unload") ~= nil or lowerName:find("descarregar") ~= nil
            local action = rounded(create("TextButton", {
                Parent = row,
                AnchorPoint = Vector2.new(1, 0),
                Position = UDim2.new(1, -16, 0, 7),
                Size = UDim2.fromOffset(115, 28),
                BackgroundColor3 = destructive and THEME.Red or THEME.Accent,
                Text = destructive and "ENCERRAR" or "EXECUTAR",
                Font = Enum.Font.GothamBold,
                TextSize = 10,
                TextColor3 = THEME.Text,
                AutoButtonColor = false,
            }), 9)
            action.MouseButton1Click:Connect(function()
                if opts.Callback then opts.Callback() end
            end)
            return action
        end

        function tab:CreateSlider(opts)
            local row = createRow(self, opts, 65)
            local valueLabel = textLabel(row, "0", 13, THEME.Accent, true)
            valueLabel.Position = UDim2.new(1, -96, 0, 5)
            valueLabel.Size = UDim2.fromOffset(78, 22)
            valueLabel.TextXAlignment = Enum.TextXAlignment.Right
            local track = rounded(create("Frame", {
                Parent = row,
                Position = UDim2.fromOffset(17, 50),
                Size = UDim2.new(1, -34, 0, 4),
                BackgroundColor3 = THEME.Stroke,
                BorderSizePixel = 0,
            }), 4)
            outline(track, THEME.Stroke, 1)
            local fill = rounded(create("Frame", {
                Parent = track,
                Size = UDim2.fromScale(0, 1),
                BackgroundColor3 = THEME.Accent,
                BorderSizePixel = 0,
            }), 4)
            local knob = rounded(create("Frame", {
                Parent = track,
                AnchorPoint = Vector2.new(0.5, 0.5),
                Position = UDim2.fromScale(0, 0.5),
                Size = UDim2.fromOffset(14, 14),
                BackgroundColor3 = THEME.Text,
                BorderSizePixel = 0,
            }), 7)
            local hitArea = create("TextButton", {
                Parent = row,
                Position = UDim2.fromOffset(11, 38),
                Size = UDim2.new(1, -22, 0, 25),
                BackgroundTransparency = 1,
                Text = "",
                AutoButtonColor = false,
            })
            local min, max = opts.Min or 0, opts.Max or 100
            local step = opts.Step or 1
            local current = nil
            local dragging = false
            local function set(value, fire)
                value = math.clamp(tonumber(value) or min, min, max)
                value = math.clamp(min + math.floor((value - min) / step + 0.5) * step, min, max)
                local changed = value ~= current
                current = value
                local alpha = (max > min) and ((value - min) / (max - min)) or 0
                fill.Size = UDim2.fromScale(alpha, 1)
                knob.Position = UDim2.fromScale(alpha, 0.5)
                valueLabel.Text = tostring(value)
                if fire and changed and opts.Callback then opts.Callback(value) end
            end
            local function fromX(x)
                local width = math.max(1, track.AbsoluteSize.X)
                local alpha = math.clamp((x - track.AbsolutePosition.X) / width, 0, 1)
                set(min + (max - min) * alpha, true)
            end
            hitArea.InputBegan:Connect(function(input)
                if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                    dragging = true
                    fromX(input.Position.X)
                end
            end)
            UI:_track(UserInputService.InputChanged:Connect(function(input)
                if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement
                    or input.UserInputType == Enum.UserInputType.Touch) then
                    fromX(input.Position.X)
                end
            end))
            UI:_track(UserInputService.InputEnded:Connect(function(input)
                if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                    dragging = false
                end
            end))
            set(opts.Default or min, false)
            if opts.Flag then UI._controls[opts.Flag] = set end
            return {Set = set}
        end

        function tab:CreateDropdown(opts)
            local row = createRow(self, opts, 46)
            local button = rounded(create("TextButton", {
                Parent = row,
                Position = UDim2.new(1, -186, 0, 7),
                Size = UDim2.fromOffset(168, 32),
                BackgroundColor3 = THEME.Background,
                Text = "",
                AutoButtonColor = false,
            }), 9)
            outline(button)
            local chosen = textLabel(button, tostring(opts.Default or "Selecionar"), 11, THEME.Text, true)
            chosen.Position = UDim2.fromOffset(10, 1)
            chosen.Size = UDim2.new(1, -30, 1, -2)
            local arrow = textLabel(button, "v", 11, THEME.Muted, true)
            arrow.Position = UDim2.new(1, -20, 0, 1)
            arrow.Size = UDim2.fromOffset(16, 29)
            arrow.TextXAlignment = Enum.TextXAlignment.Center

            local optionsFrame = create("ScrollingFrame", {
                Parent = row,
                Position = UDim2.fromOffset(15, 47),
                Size = UDim2.new(1, -30, 0, 0),
                BackgroundTransparency = 1,
                BorderSizePixel = 0,
                ScrollBarThickness = 3,
                ScrollBarImageColor3 = THEME.Accent,
                CanvasSize = UDim2.fromOffset(0, 0),
                AutomaticCanvasSize = Enum.AutomaticSize.Y,
                ScrollingDirection = Enum.ScrollingDirection.Y,
            })
            create("UIListLayout", {
                Parent = optionsFrame,
                SortOrder = Enum.SortOrder.LayoutOrder,
                Padding = UDim.new(0, 4),
            })
            local open = false
            local options = opts.Options or {}
            local current = nil
            local function setOpen(state)
                open = state
                local rows = math.min(#options, 6)
                local extra = rows * 31 + (rows > 0 and 8 or 0)
                animate(row, {Size = UDim2.new(1, -10, 0, state and (46 + extra) or 46)}, 0.2)
                optionsFrame.Size = UDim2.new(1, -30, 0, state and extra - 6 or 0)
                arrow.Text = state and "^" or "v"
                if not state and window._expanded == setOpen then window._expanded = nil end
            end
            local function set(value, fire)
                local changed = value ~= current
                current = value
                chosen.Text = tostring(value)
                if fire and changed and opts.Callback then opts.Callback(value) end
            end
            local function rebuild(list)
                options = list or {}
                for _, obj in ipairs(optionsFrame:GetChildren()) do
                    if obj:IsA("TextButton") then obj:Destroy() end
                end
                for i, option in ipairs(options) do
                    local choice = rounded(create("TextButton", {
                        Parent = optionsFrame,
                        LayoutOrder = i,
                        Size = UDim2.new(1, -7, 0, 27),
                        BackgroundColor3 = THEME.Background,
                        BorderSizePixel = 0,
                        Text = "  " .. tostring(option),
                        TextColor3 = THEME.Text,
                        TextSize = 11,
                        TextXAlignment = Enum.TextXAlignment.Left,
                        Font = Enum.Font.Gotham,
                        AutoButtonColor = false,
                    }), 7)
                    choice.MouseEnter:Connect(function()
                        animate(choice, {BackgroundColor3 = THEME.Accent}, 0.13)
                    end)
                    choice.MouseLeave:Connect(function()
                        animate(choice, {BackgroundColor3 = THEME.Background}, 0.13)
                    end)
                    choice.MouseButton1Click:Connect(function()
                        set(option, true)
                        setOpen(false)
                    end)
                end
                if open then setOpen(true) end
            end
            button.MouseButton1Click:Connect(function()
                if not open and window._expanded and window._expanded ~= setOpen then window._expanded(false) end
                if not open then window._expanded = setOpen end
                setOpen(not open)
            end)
            rebuild(options)
            set(opts.Default or options[1] or "Selecionar", false)
            if opts.Flag then UI._controls[opts.Flag] = set end
            return {
                Set = set,
                Refresh = function(_, list)
                    rebuild(list)
                    -- Revalida opcoes dinamicas sem acionar o callback indevidamente.
                    local exists = false
                    for _, item in ipairs(options) do if item == current then exists = true; break end end
                    if not exists then set(options[1] or "None", true) end
                end,
            }
        end

        function tab:CreateKeybind(opts)
            local row = createRow(self, opts, 42)
            local button = rounded(create("TextButton", {
                Parent = row,
                Position = UDim2.new(1, -154, 0, 7),
                Size = UDim2.fromOffset(136, 28),
                BackgroundColor3 = THEME.Background,
                TextColor3 = THEME.Accent,
                TextSize = 11,
                Font = Enum.Font.GothamBold,
                AutoButtonColor = false,
            }), 8)
            outline(button)
            local current = nil
            local listening = nil
            local function keyName(value)
                if typeof(value) == "EnumItem" then
                    return value.Name == "MouseButton2" and "MOUSE 2" or
                        (value.Name == "MouseButton1" and "MOUSE 1" or string.upper(value.Name))
                end
                return tostring(value)
            end
            local function set(value, fire)
                if typeof(value) ~= "EnumItem" then return end
                if opts.KeyboardOnly and value.EnumType ~= Enum.KeyCode then return end
                local changed = value ~= current
                current = value
                button.Text = keyName(current)
                if fire and changed and opts.Callback then opts.Callback(current) end
            end
            button.MouseButton1Click:Connect(function()
                if listening then return end
                button.Text = "PRESSIONE..."
                UI._captureBind = true
                listening = UI:_track(UserInputService.InputBegan:Connect(function(input)
                    local choice = nil
                    if input.KeyCode == Enum.KeyCode.Escape then
                        choice = nil
                    elseif input.KeyCode ~= Enum.KeyCode.Unknown then
                        choice = input.KeyCode
                    elseif not opts.KeyboardOnly and (input.UserInputType == Enum.UserInputType.MouseButton1
                        or input.UserInputType == Enum.UserInputType.MouseButton2
                        or input.UserInputType == Enum.UserInputType.MouseButton3) then
                        choice = input.UserInputType
                    else
                        return
                    end
                    listening:Disconnect()
                    listening = nil
                    UI._captureBind = false
                    if choice then set(choice, true) else button.Text = keyName(current) end
                end))
            end)
            set(opts.Default, false)
            if opts.Flag then UI._controls[opts.Flag] = set end
            return {Set = set}
        end

        function tab:CreateColorPicker(opts)
            local row = createRow(self, opts, 44)
            local button = rounded(create("TextButton", {
                Parent = row,
                Position = UDim2.new(1, -74, 0, 6),
                Size = UDim2.fromOffset(56, 31),
                BackgroundColor3 = THEME.Background,
                AutoButtonColor = false,
                Text = "",
            }), 9)
            outline(button)
            local preview = rounded(create("Frame", {
                Parent = button,
                Position = UDim2.fromOffset(9, 7),
                Size = UDim2.fromOffset(37, 17),
                BackgroundColor3 = opts.Default or THEME.Accent,
                BorderSizePixel = 0,
            }), 6)
            preview:SetAttribute("ColorPickerSolid", true)
            preview.BackgroundTransparency = 0
            local current = opts.Default or THEME.Accent
            local picker = nil
            local expanded = false
            local function set(color, fire)
                if typeof(color) ~= "Color3" then return end
                local changed = color ~= current
                current = color
                preview.BackgroundColor3 = current
                if picker then picker.Set(current) end
                if fire and (changed or opts.AlwaysApply) and opts.Callback then
                    opts.Callback(current)
                end
            end
            local function setOpen(state)
                expanded = state
                if state and not picker then
                    picker = hsvPicker(row, current, function(c) set(c, true) end,
                        function(conn) UI:_track(conn) end)
                end
                if picker then picker.Frame.Visible = state end
                animate(row, {Size = UDim2.new(1, -10, 0, state and 282 or 44)}, 0.18)
                if not state and window._expanded == setOpen then window._expanded = nil end
            end
            button.MouseButton1Click:Connect(function()
                if not expanded and window._expanded and window._expanded ~= setOpen then window._expanded(false) end
                if not expanded then window._expanded = setOpen end
                setOpen(not expanded)
            end)
            set(current, false)
            if opts.Flag then UI._controls[opts.Flag] = set end
            return {Set = set}
        end

        table.insert(self._tabs, tab)
        if #self._tabs == 1 then showTab(tab) end
        return tab
    end

    return window
end

Hub = UI
local Window = Hub:CreateWindow({Title = "Xanax Hub 12.1 | Black & Red"})
local AimTab = Window:CreateTab("Aimbot")
local VisTab = Window:CreateTab("Visuals")
local SelfTab = Window:CreateTab("Exploits")
local PlayersTab = Window:CreateTab("Players")
local MiscTab = Window:CreateTab("Misc")

local FOVCircle = Drawing.new("Circle")
FOVCircle.Thickness, FOVCircle.NumSides, FOVCircle.Filled, FOVCircle.Transparency, FOVCircle.Visible = 1, 100, false, 1, false

local function createDrawing(class, props)
    local obj = Drawing.new(class)
    for i, v in pairs(props) do obj[i] = v end
    return obj
end

local function hideAll(data)
    if not data then return end
    for _, l in pairs(data.Box) do l.Visible = false end
    for _, l in pairs(data.Skeleton) do l.Visible = false end
    data.Tracer.Visible, data.Name.Visible, data.Dist.Visible, data.HealthBarBG.Visible, data.HealthBarMain.Visible = false, false, false, false, false
end

local function removeESP(id)
    if Cache[id] then
        for _, obj in pairs(Cache[id]) do
            if type(obj) == "table" then for _, subObj in pairs(obj) do subObj:Remove() end else obj:Remove() end
        end
        Cache[id] = nil
    end
end

local function updateCharacterVisibility()
    local char = player.Character
    if not char then return end
    local trans = (Settings.IsFlying and Settings.FlyInvisible) and 1 or 0
    for _, part in ipairs(char:GetDescendants()) do
        if (part:IsA("BasePart") and part.Name ~= "HumanoidRootPart") or part:IsA("Decal") then part.Transparency = trans end
    end
end

local function disableFly()
    Settings.IsFlying = false
    if flyConnection then flyConnection:Disconnect(); flyConnection = nil end
    local char = player.Character
    if char then
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum then hum.PlatformStand = false; hum:ChangeState(Enum.HumanoidStateType.Running) end
        if bodyVelocity then bodyVelocity:Destroy(); bodyVelocity = nil end
        if bodyGyro then bodyGyro:Destroy(); bodyGyro = nil end
        for _, part in ipairs(char:GetDescendants()) do if part:IsA("BasePart") then part.CanCollide = true end end
    end
    updateCharacterVisibility()
end

local function enableFly()
    local char = player.Character or player.CharacterAdded:Wait()
    local hum = char:WaitForChild("Humanoid")
    local root = char:WaitForChild("HumanoidRootPart")
    if Settings.FlyMethod == "Classic" then
        hum.PlatformStand = true
        bodyVelocity = Instance.new("BodyVelocity")
        bodyVelocity.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
        bodyVelocity.Parent = root
        bodyGyro = Instance.new("BodyGyro")
        bodyGyro.MaxTorque = Vector3.new(math.huge, math.huge, math.huge)
        bodyGyro.P, bodyGyro.D, bodyGyro.Parent = 1000, 100, root
    end
    updateCharacterVisibility()
    flyConnection = RunService.Heartbeat:Connect(function()
        if not Settings.IsFlying then return end
        local moveDir = Vector3.new()
        if UserInputService:IsKeyDown(Enum.KeyCode.W) then moveDir += Vector3.new(0,0,-1) end
        if UserInputService:IsKeyDown(Enum.KeyCode.S) then moveDir += Vector3.new(0,0,1) end
        if UserInputService:IsKeyDown(Enum.KeyCode.A) then moveDir += Vector3.new(-1,0,0) end
        if UserInputService:IsKeyDown(Enum.KeyCode.D) then moveDir += Vector3.new(1,0,0) end
        if UserInputService:IsKeyDown(Enum.KeyCode.E) then moveDir += Vector3.new(0,1,0) end
        if UserInputService:IsKeyDown(Enum.KeyCode.Q) then moveDir += Vector3.new(0,-1,0) end
        local speed = UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) and (Settings.FlySpeed + Settings.FlyBoost) or Settings.FlySpeed
        if Settings.FlyMethod == "Classic" then
            bodyVelocity.Velocity = camera.CFrame:VectorToWorldSpace(moveDir) * speed
            bodyGyro.CFrame = camera.CFrame
        elseif Settings.FlyMethod == "Bypass" then
            hum:ChangeState(Enum.HumanoidStateType.Swimming)
            root.Velocity = camera.CFrame:VectorToWorldSpace(moveDir) * speed
        end
        for _, part in ipairs(char:GetDescendants()) do if part:IsA("BasePart") then part.CanCollide = false end end
    end)
end

local previousMouseBehavior = Enum.MouseBehavior.Default
local previousMouseIconEnabled = true

local function teleportCharacterToFreecamLook()
    if not Settings.IsFreecamming then return end

    local char = player.Character
    local hrp = char and char:FindFirstChild("HumanoidRootPart")
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if not char or not hrp or not hum or hum.Health <= 0 then return end

    local origin = camera.CFrame.Position
    local direction = camera.CFrame.LookVector * 5000

    local rayParams = RaycastParams.new()
    rayParams.FilterType = Enum.RaycastFilterType.Exclude
    rayParams.FilterDescendantsInstances = {char, camera}
    rayParams.IgnoreWater = false

    local result = workspace:Raycast(origin, direction, rayParams)
    if not result then return end

    -- Coloca o personagem um pouco acima do ponto atingido para evitar ficar preso no chão/parede.
    local targetPosition = result.Position + Vector3.new(0, 3, 0)

    -- Faz o personagem olhar aproximadamente na mesma direção horizontal da freecam.
    local look = camera.CFrame.LookVector
    local flatLook = Vector3.new(look.X, 0, look.Z)
    if flatLook.Magnitude < 0.001 then
        flatLook = hrp.CFrame.LookVector
        flatLook = Vector3.new(flatLook.X, 0, flatLook.Z)
    end
    if flatLook.Magnitude < 0.001 then
        flatLook = Vector3.new(0, 0, -1)
    end

    hrp.AssemblyLinearVelocity = Vector3.zero
    hrp.AssemblyAngularVelocity = Vector3.zero
    char:PivotTo(CFrame.lookAt(targetPosition, targetPosition + flatLook.Unit))
end

local function toggleFreecam(enable)
    Settings.IsFreecamming = enable

    local char = player.Character
    local hrp = char and char:FindFirstChild("HumanoidRootPart")

    if enable then
        if hrp then hrp.Anchored = true end

        previousMouseBehavior = UserInputService.MouseBehavior
        previousMouseIconEnabled = UserInputService.MouseIconEnabled

        camera.CameraType = Enum.CameraType.Scriptable

        -- Freecam estilo primeira pessoa: mouse sempre preso no centro.
        UserInputService.MouseBehavior = Enum.MouseBehavior.LockCenter
        UserInputService.MouseIconEnabled = false

        local look = camera.CFrame.LookVector
        camRotX = math.asin(math.clamp(look.Y, -1, 1))
        camRotY = math.atan2(-look.X, -look.Z)

        if freecamConnection then
            freecamConnection:Disconnect()
            freecamConnection = nil
        end

        freecamConnection = RunService.RenderStepped:Connect(function()
            if not Settings.IsFreecamming then return end

            -- Mantém o mouse travado e usa o delta diretamente.
            -- Não precisa mais segurar MouseButton2.
            UserInputService.MouseBehavior = Enum.MouseBehavior.LockCenter

            local delta = UserInputService:GetMouseDelta()
            camRotY = camRotY - (delta.X * 0.005)
            camRotX = math.clamp(
                camRotX - (delta.Y * 0.005),
                -math.rad(89),
                math.rad(89)
            )

            camera.CFrame =
                CFrame.new(camera.CFrame.Position)
                * CFrame.Angles(0, camRotY, 0)
                * CFrame.Angles(camRotX, 0, 0)

            local moveDir = Vector3.new()

            if UserInputService:IsKeyDown(Enum.KeyCode.W) then
                moveDir += Vector3.new(0, 0, -1)
            end
            if UserInputService:IsKeyDown(Enum.KeyCode.S) then
                moveDir += Vector3.new(0, 0, 1)
            end
            if UserInputService:IsKeyDown(Enum.KeyCode.A) then
                moveDir += Vector3.new(-1, 0, 0)
            end
            if UserInputService:IsKeyDown(Enum.KeyCode.D) then
                moveDir += Vector3.new(1, 0, 0)
            end
            if UserInputService:IsKeyDown(Enum.KeyCode.E) then
                moveDir += Vector3.new(0, 1, 0)
            end
            if UserInputService:IsKeyDown(Enum.KeyCode.Q) then
                moveDir += Vector3.new(0, -1, 0)
            end

            local speed =
                UserInputService:IsKeyDown(Enum.KeyCode.LeftShift)
                and (Settings.FreecamSpeed * 2)
                or Settings.FreecamSpeed

            if moveDir.Magnitude > 0 then
                camera.CFrame =
                    camera.CFrame
                    + camera.CFrame:VectorToWorldSpace(moveDir.Unit) * (speed / 10)
            end
        end)
    else
        if hrp then hrp.Anchored = false end

        if freecamConnection then
            freecamConnection:Disconnect()
            freecamConnection = nil
        end

        camera.CameraType = Enum.CameraType.Custom
        UserInputService.MouseBehavior = previousMouseBehavior
        UserInputService.MouseIconEnabled = previousMouseIconEnabled
    end
end

local function getClosestTarget()
    local target, shortestDistance = nil, math.huge
    local detectionOrigin = (Settings.AimMethod == "Camera") and (camera.ViewportSize / 2) or UserInputService:GetMouseLocation()
    for _, data in pairs(GetValidTargets(true, Settings.AimbotNPCs, Settings.TeamCheck)) do
        local char, p = data.Character, data.Player
        local part, hum, hrp = char:FindFirstChild(Settings.TargetPart), char:FindFirstChildOfClass("Humanoid"), char:FindFirstChild("HumanoidRootPart")
        if part and hum and hum.Health > 0 and hrp then
            if Settings.VisibleCheck and not IsVisible(part, char) then continue end
            local mag = (hrp.Position - camera.CFrame.Position).Magnitude
            if mag <= Settings.AimDistance then
                local screenPos, onScreen = camera:WorldToViewportPoint(part.Position)
                if onScreen then
                    local distFromOrigin = (Vector2.new(screenPos.X, screenPos.Y) - detectionOrigin).Magnitude
                    if distFromOrigin <= Settings.FOVRadius and mag < shortestDistance then target, shortestDistance = part, mag end
                end
            end
        end
    end
    return target
end

local inputBeganConn = UserInputService.InputBegan:Connect(function(input, gpe)
    if gpe then return end

    -- Clique esquerdo durante o Freecam:
    -- teleporta o personagem para o ponto que a câmera está mirando.
    if Settings.IsFreecamming and input.UserInputType == Enum.UserInputType.MouseButton1 then
        teleportCharacterToFreecamLook()
        return
    end

    if input.UserInputType == Settings.AimKey or input.KeyCode == Settings.AimKey then
        isAiming = true
    end

    if Settings.FlyEnabled and input.KeyCode == Settings.FlyKey then
        Settings.IsFlying = not Settings.IsFlying
        if Settings.IsFlying then
            if Settings.IsFreecamming then toggleFreecam(false) end
            enableFly()
        else
            disableFly()
        end
    end

    if Settings.FreecamEnabled and input.KeyCode == Settings.FreecamKey then
        Settings.IsFreecamming = not Settings.IsFreecamming
        if Settings.IsFreecamming then
            if Settings.IsFlying then disableFly() end
            toggleFreecam(true)
        else
            toggleFreecam(false)
        end
    end
end)

local inputEndedConn = UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Settings.AimKey or input.KeyCode == Settings.AimKey then isAiming = false end
end)

local Bones = {
    R15 = {{"UpperTorso", "Head"}, {"UpperTorso", "LowerTorso"}, {"LowerTorso", "LeftUpperLeg"}, {"LeftUpperLeg", "LeftLowerLeg"}, {"LeftLowerLeg", "LeftFoot"}, {"LowerTorso", "RightUpperLeg"}, {"RightUpperLeg", "RightLowerLeg"}, {"RightLowerLeg", "RightFoot"}, {"UpperTorso", "LeftUpperArm"}, {"LeftUpperArm", "LeftLowerArm"}, {"LeftLowerArm", "LeftHand"}, {"UpperTorso", "RightUpperArm"}, {"RightUpperArm", "RightLowerArm"}, {"RightLowerArm", "RightHand"}},
    R6 = {{"Torso", "Head"}, {"Torso", "Left Arm"}, {"Torso", "Right Arm"}, {"Torso", "Left Leg"}, {"Torso", "Right Leg"}}
}

local visualsWereActive = false
local lastCacheSweep = 0
local renderConn = RunService.RenderStepped:Connect(function()
    FOVCircle.Visible, FOVCircle.Radius, FOVCircle.Color = Settings.ShowFOV, Settings.FOVRadius, Settings.FOVColor
    FOVCircle.Position = (Settings.AimMethod == "Camera") and (camera.ViewportSize / 2) or UserInputService:GetMouseLocation()

    if Settings.AimbotEnabled and isAiming then
        local target = getClosestTarget()
        if target then
            local screenPos, onScreen = camera:WorldToViewportPoint(target.Position)
            if onScreen then
                if Settings.AimMethod == "Mouse" then
                    local mousePos = UserInputService:GetMouseLocation()
                    if mousemoverel then mousemoverel((screenPos.X - mousePos.X) / Settings.Smoothing, (screenPos.Y - mousePos.Y) / Settings.Smoothing) end
                elseif Settings.AimMethod == "Camera" then
                    camera.CFrame = camera.CFrame:Lerp(CFrame.new(camera.CFrame.Position, target.Position), 1 / Settings.Smoothing)
                end
            end
        end
    end

    local visualsActive = Settings.Box or Settings.Skeleton or Settings.Tracers
        or Settings.Distance or Settings.Names or Settings.Health
    if visualsActive then
        for _, data in pairs(Cache) do hideAll(data) end
        local currentTargets = GetValidTargets(true, Settings.VisualsNPCs, Settings.VisTeamCheck)
    if Settings.LocalPlayer and player.Character then table.insert(currentTargets, {Character = player.Character, Player = player}) end

    for _, targetData in pairs(currentTargets) do
        local char, p = targetData.Character, targetData.Player
        local id = p and p.UserId or char
        local hrp, hum = char:FindFirstChild("HumanoidRootPart"), char:FindFirstChildOfClass("Humanoid")
        if hrp and hum and hum.Health > 0 then
            local mag = (hrp.Position - camera.CFrame.Position).Magnitude
            if mag <= Settings.MaxDistance then
                local pos, onScreen = camera:WorldToViewportPoint(hrp.Position)
                if onScreen then
                    if not Cache[id] then
                        Cache[id] = {
                            Box = {createDrawing("Line",{}), createDrawing("Line",{}), createDrawing("Line",{}), createDrawing("Line",{}), createDrawing("Line",{}), createDrawing("Line",{}), createDrawing("Line",{}), createDrawing("Line",{}), createDrawing("Line",{}), createDrawing("Line",{}), createDrawing("Line",{}), createDrawing("Line",{})},
                            Skeleton = {}, Tracer = createDrawing("Line", {Thickness = Settings.Thickness}), Name = createDrawing("Text", {Size = 13, Center = true, Outline = true}), Dist = createDrawing("Text", {Size = 12, Center = true, Outline = true}), HealthBarBG = createDrawing("Line", {Thickness = 5, Color = Color3.new(0,0,0)}), HealthBarMain = createDrawing("Line", {Thickness = 3})
                        }
                    end
                    local data, head = Cache[id], char:FindFirstChild("Head")
                    local headPos = head and camera:WorldToViewportPoint(head.Position + Vector3.new(0, 0.5, 0))
                    local legPos = camera:WorldToViewportPoint(hrp.Position - Vector3.new(0, 3, 0))
                    if headPos and legPos then
                        local height = math.abs(headPos.Y - legPos.Y)
                        local width, x, y = height / 1.5, pos.X - (height / 1.5) / 2, pos.Y - height / 2
                        if Settings.Box then
                            local box = data.Box
                            if Settings.BoxMode == "3D" then
                                local cf, size = char:GetBoundingBox()
                                if size.Magnitude == 0 then size = Vector3.new(4, 5.5, 4) end
                                local pts, allOn = {}, true
                                local corners = {cf*CFrame.new(size.X/2,size.Y/2,size.Z/2), cf*CFrame.new(-size.X/2,size.Y/2,size.Z/2), cf*CFrame.new(-size.X/2,-size.Y/2,size.Z/2), cf*CFrame.new(size.X/2,-size.Y/2,size.Z/2), cf*CFrame.new(size.X/2,size.Y/2,-size.Z/2), cf*CFrame.new(-size.X/2,size.Y/2,-size.Z/2), cf*CFrame.new(-size.X/2,-size.Y/2,-size.Z/2), cf*CFrame.new(size.X/2,-size.Y/2,-size.Z/2)}
                                for i=1,8 do local pt, on = camera:WorldToViewportPoint(corners[i].Position); pts[i] = Vector2.new(pt.X,pt.Y); if not on or pt.Z < 0 then allOn = false end end
                                if allOn then
                                    local ed = {{1,2},{2,3},{3,4},{4,1},{5,6},{6,7},{7,8},{8,5},{1,5},{2,6},{3,7},{4,8}}
                                    for i=1,12 do box[i].From, box[i].To, box[i].Visible, box[i].Color, box[i].Thickness = pts[ed[i][1]], pts[ed[i][2]], true, Settings.ESPBoxColor, Settings.BoxThickness end
                                else for i=1,12 do box[i].Visible = false end end
                            else
                                local tl, tr, bl, br = Vector2.new(x, y), Vector2.new(x+width, y), Vector2.new(x, y+height), Vector2.new(x+width, y+height)
                                if Settings.BoxStyle == "Full" then
                                    box[1].From, box[1].To, box[2].From, box[2].To, box[3].From, box[3].To, box[4].From, box[4].To = tl, tr, bl, br, tl, bl, tr, br
                                    for i=1,4 do box[i].Visible, box[i].Color, box[i].Thickness = true, Settings.ESPBoxColor, Settings.BoxThickness end
                                    for i=5,12 do box[i].Visible = false end
                                else
                                    local l = width/4
                                    box[1].From, box[1].To, box[2].From, box[2].To, box[3].From, box[3].To, box[4].From, box[4].To = tl, tl+Vector2.new(l,0), tl, tl+Vector2.new(0,l), tr, tr-Vector2.new(l,0), tr, tr+Vector2.new(0,l)
                                    box[5].From, box[5].To, box[6].From, box[6].To, box[7].From, box[7].To, box[8].From, box[8].To = bl, bl+Vector2.new(l,0), bl, bl-Vector2.new(0,l), br, br-Vector2.new(l,0), br, br-Vector2.new(0,l)
                                    for i=1,8 do box[i].Visible, box[i].Color, box[i].Thickness = true, Settings.ESPBoxColor, Settings.BoxThickness end
                                    for i=9,12 do box[i].Visible = false end
                                end
                            end
                        end
                        if Settings.Health then
                            local hp = hum.Health / hum.MaxHealth
                            data.HealthBarBG.Visible, data.HealthBarBG.From, data.HealthBarBG.To = true, Vector2.new(x-6, y+height), Vector2.new(x-6, y)
                            data.HealthBarMain.Visible, data.HealthBarMain.From, data.HealthBarMain.To, data.HealthBarMain.Color = true, Vector2.new(x-6, y+height), Vector2.new(x-6, y+height-(height*hp)), Settings.ESPHealthColor
                        end
                        if Settings.Skeleton then
                            local rig = (hum.RigType == Enum.HumanoidRigType.R15) and "R15" or "R6"
                            local bConf = Bones[rig]
                            if #data.Skeleton ~= #bConf then for _, b in pairs(data.Skeleton) do b:Remove() end; data.Skeleton = {}; for i=1,#bConf do table.insert(data.Skeleton, createDrawing("Line", {Thickness = Settings.Thickness})) end end
                            for i, b in pairs(bConf) do
                                local p1, p2 = char:FindFirstChild(b[1]), char:FindFirstChild(b[2])
                                if p1 and p2 then
                                    local v1, o1 = camera:WorldToViewportPoint(p1.Position); local v2, o2 = camera:WorldToViewportPoint(p2.Position)
                                    if o1 and o2 then data.Skeleton[i].From, data.Skeleton[i].To, data.Skeleton[i].Color, data.Skeleton[i].Visible = Vector2.new(v1.X, v1.Y), Vector2.new(v2.X, v2.Y), Settings.ESPSkeletonColor, true end
                                end
                            end
                        end
                        if Settings.Names then data.Name.Visible, data.Name.Text, data.Name.Position, data.Name.Color = true, (p and (p.DisplayName or p.Name)) or ("[NPC] "..char.Name), Vector2.new(pos.X, y-18), Settings.ESPNameColor end
                        if Settings.Distance then data.Dist.Visible, data.Dist.Text, data.Dist.Position, data.Dist.Color = true, math.floor(mag).."m", Vector2.new(pos.X, y+height+2), Settings.ESPDistanceColor end
                        if Settings.Tracers and char ~= player.Character then data.Tracer.Visible, data.Tracer.From, data.Tracer.To, data.Tracer.Color = true, Vector2.new(camera.ViewportSize.X/2, 0), Vector2.new(pos.X, y), Settings.ESPTracerColor end
                    end
                end
            end
        end
    end
    elseif visualsWereActive then
        -- Limpa os marcadores apenas ao desligar todos os recursos visuais.
        for _, data in pairs(Cache) do hideAll(data) end
    end
    visualsWereActive = visualsActive

    -- Remove objetos de NPCs antigos, evitando acumulo de Drawing.new na sessao.
    if os.clock() - lastCacheSweep >= 6 then
        lastCacheSweep = os.clock()
        for id in pairs(Cache) do
            if typeof(id) == "Instance" and not id.Parent then removeESP(id) end
        end
    end

    if Settings.SpectateEnabled and Settings.SelectedPlayer and Settings.SelectedPlayer.Character then
        local tHum = Settings.SelectedPlayer.Character:FindFirstChildOfClass("Humanoid")
        if tHum and camera.CameraSubject ~= tHum then camera.CameraSubject = tHum end
    elseif not Settings.SpectateEnabled and not Settings.IsFreecamming then
        local mHum = player.Character and player.Character:FindFirstChildOfClass("Humanoid")
        if mHum and camera.CameraSubject ~= mHum then camera.CameraSubject = mHum end
    end
end)

task.spawn(function()
    while not isUnloaded do
        if Settings.SpinbotEnabled and player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
            local hrp = player.Character.HumanoidRootPart
            hrp.CFrame = hrp.CFrame * CFrame.Angles(0, math.rad(Settings.SpinbotSpeed), 0)
        end
        task.wait()
    end
end)

task.spawn(function()
    while not isUnloaded do
        if Settings.SelectedPlayer and Settings.SelectedPlayer.Character and player.Character then
            local mHrp, tHrp = player.Character:FindFirstChild("HumanoidRootPart"), Settings.SelectedPlayer.Character:FindFirstChild("HumanoidRootPart")
            if mHrp and tHrp then
                if Settings.FollowPlayer then mHrp.CFrame = tHrp.CFrame * CFrame.new(0, 0, 1.5)
                elseif Settings.EatPlayer then mHrp.CFrame = tHrp.CFrame * CFrame.new(0, 0, 0.5 + math.sin(tick() * 15) * 1.3) end
            end
        end
        task.wait()
    end
end)

local playerRemovedConn = Players.PlayerRemoving:Connect(function(p) removeESP(p.UserId) end)

local function unloadHub()
    if isUnloaded then return end
    isUnloaded = true
    if renderConn then renderConn:Disconnect() end
    if inputBeganConn then inputBeganConn:Disconnect() end
    if inputEndedConn then inputEndedConn:Disconnect() end
    if playerRemovedConn then playerRemovedConn:Disconnect() end
    disableFly()
    toggleFreecam(false)
    for id in pairs(Cache) do removeESP(id) end
    if FOVCircle then FOVCircle:Remove() end
    if Hub and Hub.Destroy then Hub:Destroy() end
    camera.CameraType = Enum.CameraType.Custom
end
RequestUnload = unloadHub

-- --- INTERFACE (TODOS EM UMA LINHA) ---

-- AIMBOT
AimTab:CreateLabel("Mira e filtros")
AimTab:CreateToggle({Name = "Aimbot", Flag = "AimbotEnabled", Default = false, Callback = function(v) Settings.AimbotEnabled = v end})
AimTab:CreateToggle({Name = "Mostrar FOV", Flag = "ShowFOV", Default = false, Callback = function(v) Settings.ShowFOV = v end})
AimTab:CreateToggle({Name = "Incluir NPCs", Flag = "AimbotNPCs", Default = false, Callback = function(v) Settings.AimbotNPCs = v end})
AimTab:CreateToggle({Name = "Ignorar equipe", Flag = "TeamCheck", Default = false, Callback = function(v) Settings.TeamCheck = v end})
AimTab:CreateToggle({Name = "Checar visibilidade", Flag = "VisibleCheck", Default = false, Callback = function(v) Settings.VisibleCheck = v end})
AimTab:CreateKeybind({Name = "Tecla de ativação", Flag = "AimKey", Default = Enum.UserInputType.MouseButton2, Callback = function(v) Settings.AimKey = v end})
AimTab:CreateDropdown({Name = "Método da mira", Flag = "AimMethod", Options = {"Mouse", "Camera"}, Default = "Mouse", Callback = function(v) Settings.AimMethod = v end})
AimTab:CreateLabel("Precisao e alcance")
AimTab:CreateSlider({Name = "Suavização", Flag = "Smoothing", Min = 1, Max = 10, Default = 2, Callback = function(v) Settings.Smoothing = v end})
AimTab:CreateSlider({Name = "Raio do FOV", Flag = "FOVRadius", Min = 50, Max = 500, Default = 100, Callback = function(v) Settings.FOVRadius = v end})
AimTab:CreateSlider({Name = "Distância da mira", Flag = "AimDistance", Min = 50, Max = 2000, Default = 500, Callback = function(v) Settings.AimDistance = v end})
AimTab:CreateColorPicker({Name = "Cor do FOV", Flag = "FOVColor", Default = Settings.FOVColor, Callback = function(v) Settings.FOVColor = v end})

-- VISUALS
VisTab:CreateLabel("Elementos Visuais - botao direito para mudar cada cor")
VisTab:CreateToggle({ColorFlag = "ESPNameColor", Name = "Nomes dos jogadores", Flag = "Names", Default = false, Callback = function(v) Settings.Names = v end})
VisTab:CreateToggle({ColorFlag = "ESPHealthColor", Name = "Barra de vida", Flag = "Health", Default = false, Callback = function(v) Settings.Health = v end})
VisTab:CreateToggle({ColorFlag = "ESPSkeletonColor", Name = "Esqueleto", Flag = "Skeleton", Default = false, Callback = function(v) Settings.Skeleton = v end})
VisTab:CreateToggle({ColorFlag = "ESPTracerColor", Name = "Linhas direcionais", Flag = "Tracers", Default = false, Callback = function(v) Settings.Tracers = v end})
VisTab:CreateToggle({ColorFlag = "ESPDistanceColor", Name = "Distância", Flag = "Distance", Default = false, Callback = function(v) Settings.Distance = v end})
VisTab:CreateLabel("Configurações de Box")
VisTab:CreateToggle({ColorFlag = "ESPBoxColor", Name = "Box ESP", Flag = "Box", Default = false, Callback = function(v) Settings.Box = v end})
VisTab:CreateDropdown({Name = "Modo da caixa", Flag = "BoxMode", Options = {"2D", "3D"}, Default = "2D", Callback = function(v) Settings.BoxMode = v end})
VisTab:CreateDropdown({Name = "Estilo da caixa (2D)", Flag = "BoxStyle", Options = {"Cornered", "Full"}, Default = Settings.BoxStyle, Callback = function(v) Settings.BoxStyle = v end})
VisTab:CreateLabel("Filtros e Alcance")
VisTab:CreateToggle({Name = "Incluir NPCs", Flag = "VisualsNPCs", Default = false, Callback = function(v) Settings.VisualsNPCs = v end})
VisTab:CreateToggle({Name = "Ignorar equipe", Flag = "VisTeamCheck", Default = false, Callback = function(v) Settings.VisTeamCheck = v end})
VisTab:CreateToggle({Name = "Mostrar meu personagem", Flag = "LocalPlayer", Default = false, Callback = function(v) Settings.LocalPlayer = v end})
VisTab:CreateSlider({Name = "Alcance do ESP", Flag = "MaxDistance", Min = 50, Max = 3500, Default = 500, Callback = function(v) Settings.MaxDistance = v end})
VisTab:CreateLabel("Personalização")
VisTab:CreateColorPicker({
    Name = "Cor do ESP - aplicar a todos", Flag = "ESPColor",
    Description = "Selecione uma cor para todas as partes, sem alterar as ativacoes",
    Default = Settings.ESPColor, AlwaysApply = true,
    Callback = function(v)
        Settings.ESPColor = v
        for _, flag in ipairs(ESP_COLOR_FLAGS) do
            Settings[flag] = v
            local setter = Hub and Hub._controls and Hub._controls[flag]
            if setter then setter(v, false) end
        end
    end,
})

-- EXPLOITS / SELF
SelfTab:CreateLabel("Configurações de Fly")
SelfTab:CreateToggle({Name = "Fly", Flag = "FlyEnabled", Default = false, Callback = function(v) Settings.FlyEnabled = v; if not v then disableFly() end end})
SelfTab:CreateToggle({Name = "Fly invisível", Flag = "FlyInvisible", Default = false, Callback = function(v) Settings.FlyInvisible = v; updateCharacterVisibility() end})
SelfTab:CreateKeybind({Name = "Atalho do fly", Flag = "FlyKey", Default = Enum.KeyCode.CapsLock, Callback = function(k) Settings.FlyKey = k end})
SelfTab:CreateDropdown({Name = "Método do fly", Flag = "FlyMethod", Options = {"Classic", "Bypass"}, Default = "Classic", Callback = function(v) Settings.FlyMethod = v end})
SelfTab:CreateSlider({Name = "Velocidade do fly", Flag = "FlySpeed", Min = 10, Max = 300, Default = 20, Callback = function(v) Settings.FlySpeed = v end})
SelfTab:CreateLabel("Configurações de Freecam")
SelfTab:CreateToggle({Name = "Freecam", Flag = "FreecamEnabled", Default = false, Callback = function(v) Settings.FreecamEnabled = v; if not v then toggleFreecam(false) end end})
SelfTab:CreateKeybind({Name = "Atalho da freecam", Flag = "FreecamKey", Default = Enum.KeyCode.P, Callback = function(k) Settings.FreecamKey = k end})
SelfTab:CreateSlider({Name = "Velocidade da freecam", Flag = "FreecamSpeed", Min = 5, Max = 200, Default = 20, Callback = function(v) Settings.FreecamSpeed = v end})
SelfTab:CreateLabel("SpinBot")
SelfTab:CreateToggle({Name = "Spinbot", Flag = "SpinbotEnabled", Default = false, Callback = function(v) Settings.SpinbotEnabled = v end})
SelfTab:CreateSlider({Name = "Velocidade de giro", Flag = "SpinbotSpeed", Min = 10, Max = 500, Default = 50, Callback = function(v) Settings.SpinbotSpeed = v end})

-- PLAYERS
PlayersTab:CreateLabel("Jogadores da sessao")
local function playerOption(p)
    return string.format("%s (@%s)", p.DisplayName, p.Name)
end
local function playerOptions()
    local result = {"None"}
    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= player then table.insert(result, playerOption(p)) end
    end
    return result
end
local PlayerDropdown = PlayersTab:CreateDropdown({
    Name = "Selecionar jogador", Options = playerOptions(), Default = "None",
    Callback = function(option)
        Settings.SelectedPlayer = nil
        if option == "None" then return end
        for _, p in ipairs(Players:GetPlayers()) do
            if p ~= player and playerOption(p) == option then
                Settings.SelectedPlayer = p
                break
            end
        end
    end,
})
PlayersTab:CreateButton({Name = "Atualizar jogadores", Callback = function()
    PlayerDropdown:Refresh(playerOptions())
end})
PlayersTab:CreateButton({Name = "Teleportar", Callback = function() if Settings.SelectedPlayer and Settings.SelectedPlayer.Character then player.Character:MoveTo(Settings.SelectedPlayer.Character.HumanoidRootPart.Position) end end})
PlayersTab:CreateLabel("Acoes do jogador")
PlayersTab:CreateToggle({Name = "Observar jogador", Flag = "SpectateEnabled", Default = false, Callback = function(v) Settings.SpectateEnabled = v end})
PlayersTab:CreateToggle({Name = "Puxar jogador", Flag = "PuxarLoop", Default = false, Callback = function(v) Settings.PuxarLoop = v end})
PlayersTab:CreateToggle({Name = "Seguir jogador", Flag = "FollowPlayer", Default = false, Callback = function(v) Settings.FollowPlayer = v end})
PlayersTab:CreateToggle({Name = "Acompanhar de perto", Flag = "EatPlayer", Default = false, Callback = function(v) Settings.EatPlayer = v end})

-- MISC: O PRIMEIRO CONTROLE CONFIGURA O ATALHO QUE ABRE/FECHA O MENU.
MiscTab:CreateLabel("Atalho principal do menu")
MiscTab:CreateKeybind({
    Name = "Abrir / fechar menu", Flag = "MenuToggleKey",
    KeyboardOnly = true, Default = Settings.MenuToggleKey,
    Description = "Padrão: Right Shift. Clique e pressione a nova tecla (ESC cancela).",
    Callback = function(k)
        Settings.MenuToggleKey = k
        if Hub and Hub.RefreshAppearance then Hub:RefreshAppearance() end
    end,
})
MiscTab:CreateLabel("Tamanho da janela")
MiscTab:CreateSlider({
    Name = "Largura do menu (px)", Flag = "MenuWidth", Min = 760, Max = 1200,
    Default = Settings.MenuWidth, Step = 10,
    Description = "950 px por padrao. Aumenta ou reduz a area horizontal.",
    Callback = function(value)
        Settings.MenuWidth = value
        if Hub and Hub.RefreshAppearance then Hub:RefreshAppearance() end
    end,
})
MiscTab:CreateSlider({
    Name = "Altura do menu (px)", Flag = "MenuHeight", Min = 510, Max = 780,
    Default = Settings.MenuHeight, Step = 10,
    Description = "520 px por padrao. Ajusta a area vertical da lista.",
    Callback = function(value)
        Settings.MenuHeight = value
        if Hub and Hub.RefreshAppearance then Hub:RefreshAppearance() end
    end,
})
MiscTab:CreateSlider({
    Name = "Escala do menu (%)", Flag = "MenuScale", Min = 75, Max = 115,
    Default = Settings.MenuScale, Step = 1,
    Description = "93% por padrao. Ajusta o zoom de toda a interface.",
    Callback = function(value)
        Settings.MenuScale = value
        if Hub and Hub.RefreshAppearance then Hub:RefreshAppearance() end
    end,
})
MiscTab:CreateSlider({
    Name = "Opacidade do menu (%)", Flag = "MenuOpacity", Min = 20, Max = 100,
    Default = Settings.MenuOpacity, Step = 1,
    Description = "75% por padrao. Ajusta apenas os fundos; textos continuam brancos.",
    Callback = function(value)
        Settings.MenuOpacity = value
        if Hub and Hub.RefreshAppearance then Hub:RefreshAppearance() end
    end,
})
MiscTab:CreateToggle({
    Name = "Ocultar miniatura ao minimizar", Flag = "HideDockOnMinimize", Default = Settings.HideDockOnMinimize,
    Description = "Quando ativado, minimizar esconde tambem a miniatura. Use a tecla do menu para reabrir.",
    Callback = function(v)
        Settings.HideDockOnMinimize = v
        if Hub and Hub.RefreshAppearance then Hub:RefreshAppearance() end
    end,
})
MiscTab:CreateLabel("Configurações")
MiscTab:CreateButton({Name = "Salvar configurações", Callback = SaveConfig})
MiscTab:CreateButton({Name = "Carregar configurações", Callback = LoadConfig})
MiscTab:CreateButton({Name = "Descarregar hub", Callback = unloadHub})

-- Garante os valores visuais iniciais depois de todos os controles criados.
Hub:RefreshAppearance()

-- Loop de Puxar
task.spawn(function()
    while not isUnloaded do
        if Settings.PuxarLoop and Settings.SelectedPlayer and Settings.SelectedPlayer.Character then
            local tH, mH = Settings.SelectedPlayer.Character:FindFirstChild("HumanoidRootPart"), player.Character and player.Character:FindFirstChild("HumanoidRootPart")
            if tH and mH then tH.CFrame = mH.CFrame * CFrame.new(0, 0, -3) end
        end
        task.wait(0.1)
    end
end)
