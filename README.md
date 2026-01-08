-- The Legend Leviathan Hub - Emergency Hamburg
local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/xHeptc/Kavo-UI-Library/main/source.lua"))()
local Window = Library.CreateLib("The Legend Leviathan", "Ocean")

-- Main Tab
local MainTab = Window:NewTab("Main")
local MainSection = MainTab:NewSection("Auto Features")

MainSection:NewButton("Auto Rob", "Automatically robs nearby ATMs, banks and other points", function()
    spawn(function()
        while wait(1.5) do
            if not getgenv().AutoRobEnabled then break end
            for _, v in pairs(workspace:GetDescendants()) do
                if v.Name:lower():find("atm") or v.Name:lower():find("bank") or v:FindFirstChild("ClickDetector") or v:FindFirstChild("ProximityPrompt") then
                    game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = v.CFrame + Vector3.new(0, 3, 0)
                    wait(0.5)
                    if v:FindFirstChild("ClickDetector") then
                        fireclickdetector(v.ClickDetector)
                    elseif v:FindFirstChild("ProximityPrompt") then
                        fireproximityprompt(v.ProximityPrompt)
                    end
                end
            end
        end
    end)
end)

MainSection:NewToggle("Auto Rob Loop", "Enable or disable Auto Rob", function(state)
    getgenv().AutoRobEnabled = state
    if state then print("Auto Rob activated") else print("Auto Rob deactivated") end
end)

MainSection:NewToggle("Infinite Speed & Jump", "Increased speed and jump power", function(state)
    if state then
        game.Players.LocalPlayer.Character.Humanoid.WalkSpeed = 80
        game.Players.LocalPlayer.Character.Humanoid.JumpPower = 150
    else
        game.Players.LocalPlayer.Character.Humanoid.WalkSpeed = 16
        game.Players.LocalPlayer.Character.Humanoid.JumpPower = 50
    end
end)

-- Vehicle Tab
local VehicleTab = Window:NewTab("Vehicle")
local VehicleSection = VehicleTab:NewSection("Vehicle Features")

VehicleSection:NewButton("Car Fly", "Toggle car fly mode", function()
    loadstring(game:HttpGet("https://pastebin.com/raw/7v5qV7nD"))()
end)

VehicleSection:NewToggle("No Clip", "Walk/drive through walls", function(state)
    if state then
        getgenv().Noclip = true
        while getgenv().Noclip do
            wait()
            for _, part in pairs(game.Players.LocalPlayer.Character:GetDescendants()) do
                if part:IsA("BasePart") then
                    part.CanCollide = false
                end
            end
        end
    else
        getgenv().Noclip = false
    end
end)

-- Extras Tab
local ExtraTab = Window:NewTab("Extras")
local ExtraSection = ExtraTab:NewSection("Utilities")

ExtraSection:NewButton("Rejoin Server", "Quickly rejoin the current server", function()
    game:GetService("TeleportService"):Teleport(game.PlaceId, game.Players.LocalPlayer)
end)

print("The Legend Leviathan Hub loaded!")
