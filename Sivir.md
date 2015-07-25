
    require('Inspired')

    AddInfo("Info1", "Sivir")
    AddButton("Q", "Use [Q] in Combo", true)
    AddButton("E", "Use [E] in Combo", true)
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
		
	    	if CanUseSpell(myHero, _E) == READY and GetButtonValue("E") then
			if ValidTarget(target, GetCastRange(myHero, _E)) then
				local EPred = GetPredictionForPlayer(myHeroPos, target, GetMoveSpeed(target), 1600, 250, GetCastRange(myHero, _Q), 80, false, true)			
				if EPred.HitChance == 1 then
					CastSkillShot(_E, EPred.PredPos.x, EPred.PredPos.y, EPred.PredPos.z)
				end
			end
		end
	end	
    end)