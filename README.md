local RunService = game:GetService("RunService")

local TempoTotal = 0
local TempoGameplay = 0

local Inicio = tick()
local Ultimo = tick()

-- Mude para true quando detectar uma cutscene
local EmCutscene = false

RunService.RenderStepped:Connect(function()

    local Agora = tick()
    local Delta = Agora - Ultimo
    Ultimo = Agora

    TempoTotal = Agora - Inicio

    if not EmCutscene then
        TempoGameplay += Delta
    end

    -- Atualize aqui os dois textos da interface:
    -- Total: TempoTotal
    -- Gameplay: TempoGameplay

end)
