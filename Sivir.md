    require('Inspired')

    AddInfo("Sivir", "Sivir")
    AddButton("Q", "Use [Q] in Combo", true)
    AddButton("W", "Use [W] in Combo", true)
    AddKey("Combo", "Do Combo", string.byte(" "))
    AddKey("LastHit", "Do LastHit", string.byte("X"))
    AddKey("LaneClear", "Do LaneClear", string.byte("V"))

    local myHero = GetMyHero()

    OnLoop(function(myHero)
	DrawMenu()
	myHeroPos = GetOrigin(myHero)
	local target = GetCurrentTarget()
	if GetKeyValue("Combo") then 
	
	    	if CanUseSpell(myHero, _Q) == READY and GetButtonValue("Q") then
			if ValidTarget(target, GetCastRange(myHero, _Q)) then
				local QPred = GetPredictionForPlayer(myHeroPos, target, GetMoveSpeed(target), 2000, 250, GetCastRange(myHero, _Q), 60, true, true)			
				if QPred.HitChance == 1 then
					CastSkillShot(_Q, QPred.PredPos.x, QPred.PredPos.y, QPred.PredPos.z)
				end
			end
		end
		
	    	if CanUseSpell(myHero, _W) == READY and GetButtonValue("W") then
			if ValidTarget(target, GetCastRange(myHero, _W)) then
				local WPred = GetPredictionForPlayer(myHeroPos, target, GetMoveSpeed(target), 1600, 250, GetCastRange(myHero, _Q), 80, false, true)			
				if WPred.HitChance == 1 then
					CastSkillShot(_W, WPred.PredPos.x, WPred.PredPos.y, WPred.PredPos.z)
				end
			end
		end
	end	
    end)