local Players = game:GetService("Players")
local lp = Players.LocalPlayer

local function getChar()
    return lp.Character or lp.CharacterAdded:Wait()
end

local function safeWaitForHRP(char, timeout)
    timeout = timeout or 5
    local ok, hrp = pcall(function() return char:WaitForChild("HumanoidRootPart", timeout) end)
    if ok then return hrp end
    return nil
end

local function tpTo(vec3)
    local char = getChar()
    local hrp = safeWaitForHRP(char)
    if hrp then
        pcall(function() hrp.CFrame = CFrame.new(vec3) end)
    end
end

local function startLoop(coords, shouldRunFunc, runningFlagTable, flagKey)
    if runningFlagTable[flagKey] then return end
    runningFlagTable[flagKey] = true

    task.spawn(function()
        while shouldRunFunc() do
            local char = getChar()
            local hrp = safeWaitForHRP(char)
            if not hrp then
                task.wait(0.5)
                continue
            end

            for _, c in ipairs(coords) do
                if not shouldRunFunc() then break end
                pcall(function()
                    hrp.CFrame = CFrame.new(c[1], c[2], c[3])
                end)
                task.wait(1)
            end
        end
        runningFlagTable[flagKey] = false
    end)
end

-----------------------------------------------------

local Rayfield = loadstring(game:HttpGet("https://sirius.menu/rayfield"))()

local Janela = Rayfield:CreateWindow({
    Name = "Auto Farm | By Efraim",
    LoadingTitle = "Carregando...",
    LoadingSubtitle = "Auto System",
})

local Tab = Janela:CreateTab("Auto Farm")

-----------------------------------------------------
-- COORDENADAS
-----------------------------------------------------

-- FARLENDS (CORRIGIDO)
local farlends = {
    {-2451, -116, 1803},
    {-2430, -116, 1783},
    {-2412, -116, 1803},
    {-2431, -116, 1822},
    {-2392, -116, 1888},
    {-2371, -116, 1908},
    {-2372, -116, 1869},
    {-2351, -116, 1889},
}

-- AETHER
local aether = {
    {2029,-119,1756},{2051,-119,1733},{2027,-119,1710},
    {2006,-119,1734},{2006,-119,1664},{2028,-119,1642},
    {2053,-119,1665},{2095,-107,1691},{2095,-107,1723},
    {2095,-107,1755},{2121,-107,1756},{2122,-107,1725},
    {2120,-107,1692},{1972,-107,1637},{1972,-107,1664},
}

-- END
local endCoords = {
    {-104,-134,1654},{-76,-134,1681},{-49,-134,1653},
    {-76,-134,1626},{-8,-134,1664},{19,-134,1639},
    {19,-134,1692},{7,-126,1726},{-19,-126,1752},
    {5,-126,1782},{-77,-134,1754},{-106,-134,1727},
    {-103,-134,1780},
}

-- NETHER
local nether = {
    {-50,-70,-524},{-28,-70,-544},{-50,-70,-565},
    {-49,-42,-566},{-28,-42,-545},{-48,-42,-523},
    {-71,-42,-546},{-87,-42,-543},{-11,-42,-543},
}

-- OBSIDIAN
local obsidian = {
    {-50,-6,-610},{-68,-6,-634},{-29,-6,-633},
    {-13,-6,-597},{7,-6,-573},{-84,-6,-596},
    {-107,-6,-574},{-104,-6,-525},{-83,-6,-499},
    {-48,-6,-525},{-49,-6,-490},{-69,-6,-467},
    {-28,-6,-466},{-12,-6,-502},{3,-6,-527},
}

-- ⭐ NETHERITE (NOVO)
local netherite = {
    {7,201,-470},{29,201,-492},{27,201,-524},
    {7,201,-550},{31,201,-577},{29,201,-605},
    {8,201,-630},{-50,201,-608},{-49,201,-491},
    {-107,201,-470},{-129,201,-492},{-109,201,-550},
    {-129,201,-608},{-107,201,-629},
}

-----------------------------------------------------
-- FLAGS
-----------------------------------------------------
local running = {
    far = false,
    ath = false,
    aend = false,
    nth = false,
    obs = false,
    nthr = false,  -- ⭐ nova flag
}

-----------------------------------------------------
-- AUTO FARLENDS
-----------------------------------------------------
local far = false
Tab:CreateToggle({
    Name = "Auto Farlends",
    CurrentValue = false,
    Callback = function(v)
        far = v
        if v then
            startLoop(farlends, function() return far end, running, "far")
        end
    end
})

-----------------------------------------------------
-- AUTO AETHER
-----------------------------------------------------
local ath = false
Tab:CreateToggle({
    Name = "Auto Aether",
    CurrentValue = false,
    Callback = function(v)
        ath = v
        if v then
            startLoop(aether, function() return ath end, running, "ath")
        end
    end
})

-----------------------------------------------------
-- AUTO END
-----------------------------------------------------
local aend = false
Tab:CreateToggle({
    Name = "Auto End",
    CurrentValue = false,
    Callback = function(v)
        aend = v
        if v then
            startLoop(endCoords, function() return aend end, running, "aend")
        end
    end
})

-----------------------------------------------------
-- AUTO NETHER
-----------------------------------------------------
local nth = false
Tab:CreateToggle({
    Name = "Auto Nether",
    CurrentValue = false,
    Callback = function(v)
        nth = v
        if v then
            startLoop(nether, function() return nth end, running, "nth")
        end
    end
})

-----------------------------------------------------
-- AUTO OBSIDIAN
-----------------------------------------------------
local obs = false
Tab:CreateToggle({
    Name = "Auto Obsidian",
    CurrentValue = false,
    Callback = function(v)
        obs = v
        if v then
            startLoop(obsidian, function() return obs end, running, "obs")
        end
    end
})

-----------------------------------------------------
-- ⭐ AUTO NETHERITE (NOVO)
-----------------------------------------------------
local nthr = false
Tab:CreateToggle({
    Name = "Auto Netherite",
    CurrentValue = false,
    Callback = function(v)
        nthr = v
        if v then
            startLoop(netherite, function() return nthr end, running, "nthr")
        end
    end
})
