Welcome to the DnD-Homebrew wiki!
<input class="monster_confirm_flag" type="hidden" name="attr_monster_confirm_flag">
<div class="licensecontainer compendium-drop-target monsters">

<input class="npc_toggle" name="attr_npc" type="hidden" value="0">
<input type="hidden" class="npcspellcastingflag" name="attr_npcspellcastingflag">

<input type="hidden" class="toggleflag" name="attr_rtype">
<div class="advantagetoggle">
    <input type="radio" class="toggle-left" name="attr_advantagetoggle" value="{{query=1}} {{advantage=1}} {{r2=[[@{d20}"><span data-i18n="adv-u">ADVANTAGE</span>
    <input type="radio" class="toggle-center" name="attr_advantagetoggle" value="{{query=1}} {{normal=1}} {{r2=[[0d20" checked="checked"><span data-i18n="norm-u">NORMAL</span>
    <input type="radio" class="toggle-right" name="attr_advantagetoggle" value="{{query=1}} {{disadvantage=1}} {{r2=[[@{d20}"><span data-i18n="disadv-u">DISADVANTAGE</span>
</div>

<input type="hidden" class="toggleflag" name="attr_wtype">
<div class="advantagetoggle whispertoggle">
    <input type="radio" class="toggle-left" name="attr_whispertoggle" value="" checked="checked"><span data-i18n="public:-u">PUBLIC</span>
    <input type="radio" class="toggle-right" name="attr_whispertoggle" value="/w gm "><span data-i18n="to-gm:-u">TO <span class="togm">GM</span></span>
</div>

<div class="container npc" style="width: 350px;">
    <input class="npc_options-flag" type="checkbox" name="attr_npc_options-flag" checked="checked"><span>y</span>
    <div class="npc_options">
        <div class="row title">
            <span data-i18n="npc-options-u">NPC OPTIONS</span>
        </div>
        <div class="row">
            <span data-i18n="name-u">NAME</span>
            <input type="text" name="attr_npc_name">
        </div>
        <div class="row">
            <span data-i18n="npc-type-u">NPC TYPE</span>
            <input type="text" name="attr_npc_type" placeholder="Medium fiend, any evil alignment" data-i18n-placeholder="npc-type-place">
        </div>
        <div class="row">
            <span data-i18n="armor-class-u">ARMOR CLASS</span>
            <input class="num" type="text" name="attr_npc_ac" placeholder="10">
            <span data-i18n="type-u">TYPE</span>
            <input type="text" name="attr_npc_actype" placeholder="scale mail" data-i18n-placeholder="npc-armor-place" value="">
        </div>
        <div class="row">
            <span data-i18n="hit-points-u">HIT POINTS</span>
            <input class="num" type="text" name="attr_hp_max" placeholder="82">
            <span data-i18n="formula-u">FORMULA</span>
            <input type="text" name="attr_npc_hpformula" placeholder="11d8 + 33">
        </div>
        <div class="row">
            <span data-i18n="speed-u">SPEED</span>
            <input type="text" name="attr_npc_speed" placeholder="30 ft., fly 60ft." data-i18n-placeholder="npc-speed-place">
        </div>
        <div class="spacer"></div>
        <div class="row">
            <span data-i18n="attributes-u">ATTRIBUTES</span>
        </div>
        <div class="row">
            <span data-i18n="str-u">STR</span>
            <input class="num" type="text" name="attr_strength_base" value="10">
            <span data-i18n="dex-u">DEX</span>
            <input class="num" type="text" name="attr_dexterity_base" value="10">
            <span data-i18n="con-u">CON</span>
            <input class="num" type="text" name="attr_constitution_base" value="10">
            <span data-i18n="int-u">INT</span>
            <input class="num" type="text" name="attr_intelligence_base" value="10">
            <span data-i18n="wis-u">WIS</span>
            <input class="num" type="text" name="attr_wisdom_base" value="10">
            <span data-i18n="cha-u">CHA</span>
            <input class="num" type="text" name="attr_charisma_base" value="10">
        </div>
        <div class="spacer"></div>
        <div class="row">
            <span data-i18n="saves-u">SAVES</span>
        </div>
        <div class="row">
            <span data-i18n="str-u">STR</span>
            <input class="num" type="text" name="attr_npc_str_save_base" placeholder="0">
            <span data-i18n="dex-u">DEX</span>
            <input class="num" type="text" name="attr_npc_dex_save_base" placeholder="0">
            <span data-i18n="con-u">CON</span>
            <input class="num" type="text" name="attr_npc_con_save_base" placeholder="0">
            <span data-i18n="int-u">INT</span>
            <input class="num" type="text" name="attr_npc_int_save_base" placeholder="0">
            <span data-i18n="wis-u">WIS</span>
            <input class="num" type="text" name="attr_npc_wis_save_base" placeholder="0">
            <span data-i18n="cha-u">CHA</span>
            <input class="num" type="text" name="attr_npc_cha_save_base" placeholder="0">
            <input type="hidden" name="attr_npc_str_save" value="@{strength_mod}">
            <input type="hidden" name="attr_npc_dex_save" value="@{dexterity_mod}">
            <input type="hidden" name="attr_npc_con_save" value="@{constitution_mod}">
            <input type="hidden" name="attr_npc_int_save" value="@{intelligence_mod}">
            <input type="hidden" name="attr_npc_wis_save" value="@{wisdom_mod}">
            <input type="hidden" name="attr_npc_cha_save" value="@{charisma_mod}">
        </div>
        <div class="spacer"></div>
        <div class="row">
            <span data-i18n="skills-u">SKILLS</span>
        </div>
        <div class="row skills-list" data-i18n-list="skills-list">
            <div class="col">
                <div class="row" data-i18n-list-item="acrobatics">
                    <span data-i18n="acrobatics-u">ACROBATICS</span>
                    <input class="num" type="text" name="attr_npc_acrobatics_base" placeholder="0">
                </div>
                <div class="row" data-i18n-list-item="animal_handling">
                    <span data-i18n="animal_handling-u">ANIMAL HANDLING</span>
                    <input class="num" type="text" name="attr_npc_animal_handling_base" placeholder="0">
                </div>
                <div class="row" data-i18n-list-item="arcana">
                    <span data-i18n="arcana-u">ARCANA</span>
                    <input class="num" type="text" name="attr_npc_arcana_base" placeholder="0">
                </div>
                <div class="row" data-i18n-list-item="athletics">
                    <span data-i18n="athletics-u">ATHLETICS</span>
                    <input class="num" type="text" name="attr_npc_athletics_base" placeholder="0">
                </div>
                <div class="row" data-i18n-list-item="deception">
                    <span data-i18n="deception-u">DECEPTION</span>
                    <input class="num" type="text" name="attr_npc_deception_base" placeholder="0">
                </div>
                <div class="row" data-i18n-list-item="history">
                    <span data-i18n="history-u">HISTORY</span>
                    <input class="num" type="text" name="attr_npc_history_base" placeholder="0">
                </div>
            </div>
            <div class="col" data-i18n-list-sublist>
                <div class="row" data-i18n-list-item="insight">
                    <span data-i18n="insight-u">INSIGHT</span>
                    <input class="num" type="text" name="attr_npc_insight_base" placeholder="0">
                </div>
                <div class="row" data-i18n-list-item="intimidation">
                    <span data-i18n="intimidation-u">INTIMIDATION</span>
                    <input class="num" type="text" name="attr_npc_intimidation_base" placeholder="0">
                </div>
                <div class="row" data-i18n-list-item="investigation">
                    <span data-i18n="investigation-u">INVESTIGATION</span>
                    <input class="num" type="text" name="attr_npc_investigation_base" placeholder="0">
                </div>
                <div class="row" data-i18n-list-item="medicine">
                    <span data-i18n="medicine-u">MEDICINE</span>
                    <input class="num" type="text" name="attr_npc_medicine_base" placeholder="0">
                </div>
                <div class="row" data-i18n-list-item="nature">
                    <span data-i18n="nature-u">NATURE</span>
                    <input class="num" type="text" name="attr_npc_nature_base" placeholder="0">
                </div>
                <div class="row" data-i18n-list-item="perception">
                    <span data-i18n="perception-u">PERCEPTION</span>
                    <input class="num" type="text" name="attr_npc_perception_base" placeholder="0">
                </div>
            </div>
            <div class="col" data-i18n-list-sublist>
                <div class="row" data-i18n-list-item="performance">
                    <span data-i18n="performance-u">PERFORMANCE</span>
                    <input class="num" type="text" name="attr_npc_performance_base" placeholder="0">
                </div>
                <div class="row" data-i18n-list-item="persuasion">
                    <span data-i18n="persuasion-u">PERSUASION</span>
                    <input class="num" type="text" name="attr_npc_persuasion_base" placeholder="0">
                </div>
                <div class="row" data-i18n-list-item="religion">
                    <span data-i18n="religion-u">RELIGION</span>
                    <input class="num" type="text" name="attr_npc_religion_base" placeholder="0">
                </div>
                <div class="row" data-i18n-list-item="sleight_of_hand">
                    <span data-i18n="sleight_of_hand-u">SLEIGHT OF HAND</span>
                    <input class="num" type="text" name="attr_npc_sleight_of_hand_base" placeholder="0">
                </div>
                <div class="row" data-i18n-list-item="stealth">
                    <span data-i18n="stealth-u">STEALTH</span>
                    <input class="num" type="text" name="attr_npc_stealth_base" placeholder="0">
                </div>
                <div class="row" data-i18n-list-item="survival">
                    <span data-i18n="survival-u">SURVIVAL</span>
                    <input class="num" type="text" name="attr_npc_survival_base" placeholder="0">
                </div>
            </div>
            <input type="hidden" name="attr_npc_acrobatics" value="@{dexterity_mod}">
            <input type="hidden" name="attr_npc_animal_handling" value="@{wisdom_mod}">
            <input type="hidden" name="attr_npc_arcana" value="@{intelligence_mod}">
            <input type="hidden" name="attr_npc_athletics" value="@{strength_mod}">
            <input type="hidden" name="attr_npc_deception" value="@{charisma_mod}">
            <input type="hidden" name="attr_npc_history" value="@{intelligence_mod}">
            <input type="hidden" name="attr_npc_insight" value="@{wisdom_mod}">
            <input type="hidden" name="attr_npc_intimidation" value="@{charisma_mod}">
            <input type="hidden" name="attr_npc_investigation" value="@{intelligence_mod}">
            <input type="hidden" name="attr_npc_medicine" value="@{wisdom_mod}">
            <input type="hidden" name="attr_npc_nature" value="@{intelligence_mod}">
            <input type="hidden" name="attr_npc_perception" value="@{wisdom_mod}">
            <input type="hidden" name="attr_npc_performance" value="@{charisma_mod}">
            <input type="hidden" name="attr_npc_persuasion" value="@{charisma_mod}">
            <input type="hidden" name="attr_npc_religion" value="@{intelligence_mod}">
            <input type="hidden" name="attr_npc_sleight_of_hand" value="@{dexterity_mod}">
            <input type="hidden" name="attr_npc_stealth" value="@{dexterity_mod}">
            <input type="hidden" name="attr_npc_survival" value="@{wisdom_mod}">
        </div>
        <div class="row">
            <span data-i18n="damage-vuln-u">DAMAGE VULNERABILITIES</span>
            <input type="text" name="attr_npc_vulnerabilities" placeholder="fire" data-i18n-placeholder="npc-dmg-vuln-place">
        </div>
        <div class="row">
            <span data-i18n="damage-res-u">DAMAGE RESISTANCES</span>
            <input type="text" name="attr_npc_resistances" placeholder="cold" data-i18n-placeholder="npc-dmg-res-place">
        </div>
        <div class="row">
            <span data-i18n="damage-imm-u">DAMAGE IMMUNITIES</span>
            <input type="text" name="attr_npc_immunities" placeholder="lighting, thunder" data-i18n-placeholder="npc-dmg-imm-place">
        </div>
        <div class="row">
            <span data-i18n="cond-imm-u">CONDITION IMMUNITIES</span>
            <input type="text" name="attr_npc_condition_immunities" placeholder="charmed" data-i18n-placeholder="npc-cond-imm-place">
        </div>
        <div class="row">
            <span data-i18n="senses-u">SENSES</span>
            <input type="text" name="attr_npc_senses" placeholder="darkvision 120ft., passive Perception 16" data-i18n-placeholder="npc-senses-place">
        </div>
        <div class="row">
            <span data-i18n="langs-u">LANGUAGES</span>
            <input type="text" name="attr_npc_languages" placeholder="Abyssal, Common, Infernal" value="—" data-i18n-placeholder="npc-langs-place">
        </div>
        <div class="row">
            <span data-i18n="challenge-u">CHALLENGE</span>
            <input class="num" type="text" name="attr_npc_challenge" placeholder="1">
            <span data-i18n="xp-u">XP</span>
            <input type="text" name="attr_npc_xp" placeholder="250">
        </div>
        <div class="row">
            <span data-i18n="token_size-u">TOKEN SIZE</span>
            <input class="text" name="attr_token_size" value="1" placeholder="1">
        </div>
        <div class="row">
            <input class="npcspellcastingflag" type="checkbox" name="attr_npcspellcastingflag" value="1">
            <span data-i18n="spellcast-npc-u">SPELLCASTING NPC</span>
            <div class="npcspelloptions">
                <span data-i18n="spell-ability-u">SPELLCASTING ABILITY</span>
                <select name="attr_spellcasting_ability" style="margin: 0px; width: auto; padding: 0px; height: 15px;">
                    <option value="0*" data-i18n="none-u">NONE</option>
                    <option value="@{strength_mod}+" data-i18n="strength-u">STRENGTH</option>
                    <option value="@{dexterity_mod}+" data-i18n="dexterity-u">DEXTERITY</option>
                    <option value="@{constitution_mod}+" data-i18n="constitution-u">CONSTITUTION</option>
                    <option value="@{intelligence_mod}+" data-i18n="intelligence-u">INTELLIGENCE</option>
                    <option value="@{wisdom_mod}+" data-i18n="wisdom-u">WISDOM</option>
                    <option value="@{charisma_mod}+" data-i18n="charisma-u">CHARISMA</option>
                </select>
            </div> 
            <div class="npcspelloptions">
                <div class="row">
                    <span data-i18n="glob-atk-mod:-u">GLOBAL MAGIC ATTACK MODIFIER:</span>
                    <input type="text" class="num" name="attr_globalmagicmod" placeholder="0" value="0">
                </div>
                <div class="row">
                    <span data-i18n="magic-caster-lvl:-u">MAGIC CASTER LEVEL:</span>
                    <input type="text" class="num" name="attr_caster_level">
                </div>
                <div class="row">
                    <span data-i18n="spell_dc_mod:-u">SPELL SAVE DC MOD:</span>
                    <input type="text" class="num" name="attr_spell_dc_mod" placeholde="0" value="0">
                </div>
            </div>
        </div>
        <div class="row">
            <input type="checkbox" name="attr_npcreactionsflag" value="1">
            <span data-i18n="has-reaction-u">HAS REACTIONS</span>
        </div>
        <div class="row">
            <span data-i18n="leg-actions:-u">LEGENDARY ACTIONS:</span>
            <input class="num" type="text" name="attr_npc_legendary_actions" value="0" placeholder="0">
        </div>
        <div class="row title">
            <span data-i18n="gen-opts-u">GENERAL OPTIONS</span>
        </div>
        <div class="row">
        <input type="checkbox" name="attr_npc" value="1">
            <span data-i18n="npc-u">NPC</span>
        </div>
        <div class="row">
            <span data-i18n="roll-queries:-u">ROLL QUERIES:</span>
            <select name="attr_rtype">
                <option value="{{always=1}} {{r2=[[@{d20}" data-i18n="always-adv">Always Roll Advantage</option>
                <option value="@{advantagetoggle}" data-i18n="adv-toggle">Advantage Toggle</option>
                <option value="{{query=1}} ?{Advantage?|Normal Roll,&#123&#123normal=1&#125&#125 &#123&#123r2=[[0d20|Advantage,&#123&#123advantage=1&#125&#125 &#123&#123r2=[[@{d20}|Disadvantage,&#123&#123disadvantage=1&#125&#125 &#123&#123r2=[[@{d20}}" data-i18n="query-adv">Query Advantage</option>
                <option value="{{normal=1}} {{r2=[[0d20" data-i18n="never-adv">Never Roll Advantage</option>
            </select>
        </div>
        <div class="row">
            <span data-i18n="whisp-rolls-gm:-u">WHISPER ROLLS TO GM:</span>
            <select name="attr_wtype">
                <option value="" data-i18n="never-whisper-roll">Never Whisper Rolls</option>
                <option value="@{whispertoggle}" data-i18n="toggle-roll-whisper">Whisper Toggle</option>
                <option value="?{Whisper?|Public Roll,|Whisper Roll,/w gm }" data-i18n="query-whisper-roll">Query Whisper</option>
                <option value="/w gm " data-i18n="always-whisper-roll">Always Whisper Rolls</option>
            </select>
        </div>
        <div class="row">
            <span data-i18n="auto-dmg-roll:-u">AUTO DAMAGE ROLL:</span>
            <select class="dtype" name="attr_dtype">
                <option value="pick" data-i18n="never-dmg">Don't Auto Roll Damage</option>
                <option value="full" data-i18n="always-dmg">Auto Roll Damage & Crit</option>
            </select>
        </div>
        <div class="row">
            <span data-i18n="npc-name-in-rolls:-u">NPC NAME IN ROLLS:</span>
            <select name="attr_npc_name_flag">
                <option value="{{name=@{npc_name}}}" data-i18n="show">Show</option>
                <option value="0" data-i18n="hide">Hide</option>
            </select>
        </div>
        <div class="row">
            <input type="checkbox" name="attr_init_tiebreaker" value="@{dexterity}/100">
            <span data-i18n="add-dex-tiebreaker-u">ADD DEX TIEBREAKER TO INITIATIVE</span>
        </div>
    </div>
    <div class="display">
        <div class="row title red">
            <button type="roll" name="roll_npc_init" style="width: 100%;" value="@{wtype}&{template:npc} @{npc_name_flag} {{rname=^{init}}} {{mod=[[[[@{initiative_bonus}]][DEX]]]}} {{r1=[[@{d20}+[[@{initiative_bonus}]][DEX] &{tracker}]]}} {{normal=1}} {{type=Initiative}}">
                <span name="attr_npc_name"></span>
            </button>
        </div>
        <div class="row subtitle" style="margin-top: -5px;">
            <span class="italics" name="attr_npc_type"></span>
        </div>
        <div class="triangle"></div>
        <div class="row red" style="position:relative;">
            <span data-i18n="ac" class="bold">Armor Class</span>
            <span class="num" name="attr_npc_ac"></span>
            <input class="actype" type="hidden" name="attr_npc_actype" value="">
            <span class="parens" name="attr_npc_actype"></span>
            <button type="roll" name="roll_npc_init" style="position: absolute; right: 5px; height: 30px; width: 20px;" value="@{wtype}&{template:npc} @{npc_name_flag} {{rname=^{init}}} {{mod=[[[[@{initiative_bonus}]][DEX]]]}} {{r1=[[@{d20}+[[@{initiative_bonus}]][DEX] &{tracker}]]}} {{normal=1}} {{type=Initiative}}">
                <span class="npc-init-die">t</span>
                <span style="display: block;">INIT</span>
            </button>
        </div>
        <div class="row red">
            <span data-i18n="hp" class="bold">Hit Points</span>
            <span class="num3" name="attr_hp_max"></span>
            <button type="roll" name="roll_npc_hpformula" value="@{wtype}&{template:npc} {{type=Hit Points}} {{normal=1}} @{npc_name_flag} {{rname=^{hp}}} {{mod=@{npc_hpformula}}} {{r1=[[@{npc_hpformula}]]}} charname=@{character_name}">
                <span class="parens" name="attr_npc_hpformula" style="font-size: 12px; font-weight: normal;"></span>
            </button>
        </div>
        <div class="row red">
            <span data-i18n="speed" class="bold">Speed</span>
            <span name="attr_npc_speed"></span>
        </div>
        <div class="triangle"></div>
        <div class="row red">
            <div class="attr-container">
                <button type="roll" name="roll_npc_str" value="@{wtype}&{template:npc} @{npc_name_flag} {{rname=^{strength}}} {{mod=[[[[@{strength_mod}]][STR]]]}} {{r1=[[@{d20}+[[@{strength_mod}]][STR]]]}} @{rtype}+[[@{strength_mod}]][STR]]]}} {{type=Ability}}">
                    <span class="bold" data-i18n="str-u">STR</span>
                    <span name="attr_strength"></span>
                    <input class="negativeflag" type="hidden" name="attr_npc_str_negative" value="0">
                    <span class="npcattr" name="attr_strength_mod"></span>
                </button>
            </div>
            <div class="attr-container">
                <button type="roll" name="roll_npc_dex" value="@{wtype}&{template:npc} @{npc_name_flag} {{rname=^{dexterity}}} {{mod=[[[[@{dexterity_mod}]][DEX]]]}} {{r1=[[@{d20}+[[@{dexterity_mod}]][DEX]]]}} @{rtype}+[[@{dexterity_mod}]][DEX]]]}} {{type=Ability}}">
                    <span class="bold" data-i18n="dex-u">DEX</span>
                    <span name="attr_dexterity"></span>
                    <input class="negativeflag" type="hidden" name="attr_npc_dex_negative" value="0">
                    <span class="npcattr" name="attr_dexterity_mod"></span>
                </button>
            </div>
            <div class="attr-container">
                <button type="roll" name="roll_npc_con" value="@{wtype}&{template:npc} @{npc_name_flag} {{rname=^{constitution}}} {{mod=[[[[@{constitution_mod}]][CON]]]}} {{r1=[[@{d20}+[[@{constitution_mod}]][CON]]]}} @{rtype}+[[@{constitution_mod}]][CON]]]}} {{type=Ability}}">
                    <span class="bold" data-i18n="con-u">CON</span>
                    <span name="attr_constitution"></span>
                    <input class="negativeflag" type="hidden" name="attr_npc_con_negative" value="0">
                    <span class="npcattr" name="attr_constitution_mod"></span>
                </button>
            </div>
            <div class="attr-container">
                <button type="roll" name="roll_npc_int" value="@{wtype}&{template:npc} @{npc_name_flag} {{rname=^{intelligence}}} {{mod=[[[[@{intelligence_mod}]][INT]]]}} {{r1=[[@{d20}+[[@{intelligence_mod}]][INT]]]}} @{rtype}+[[@{intelligence_mod}]][INT]]]}} {{type=Ability}}">
                    <span class="bold" data-i18n="int-u">INT</span>
                    <span name="attr_intelligence"></span>
                    <input class="negativeflag" type="hidden" name="attr_npc_int_negative" value="0">
                    <span class="npcattr" name="attr_intelligence_mod"></span>
                </button>
            </div>
            <div class="attr-container">
                <button type="roll" name="roll_npc_wis" value="@{wtype}&{template:npc} @{npc_name_flag} {{rname=^{wisdom}}} {{mod=[[[[@{wisdom_mod}]][WIS]]]}} {{r1=[[@{d20}+[[@{wisdom_mod}]][WIS]]]}} @{rtype}+[[@{wisdom_mod}]][WIS]]]}} {{type=Ability}}">
                    <span class="bold" data-i18n="wis-u">WIS</span>
                    <span name="attr_wisdom"></span>
                    <input class="negativeflag" type="hidden" name="attr_npc_wis_negative" value="0">
                    <span class="npcattr" name="attr_wisdom_mod"></span>
                </button>
            </div>
            <div class="attr-container">
                <button type="roll" name="roll_npc_cha" value="@{wtype}&{template:npc} @{npc_name_flag} {{rname=^{charisma}}} {{mod=[[[[@{charisma_mod}]][CHA]]]}} {{r1=[[@{d20}+[[@{charisma_mod}]][CHA]]]}} @{rtype}+[[@{charisma_mod}]][CHA]]]}} {{type=Ability}}">
                    <span class="bold" data-i18n="cha-u">CHA</span>
                    <span name="attr_charisma"></span>
                    <input class="negativeflag" type="hidden" name="attr_npc_cha_negative" value="0">
                    <span class="npcattr" name="attr_charisma_mod"></span>
                </button>
            </div>
        </div>
        <div class="triangle"></div>
        <input class="flag" type="hidden" name="attr_npc_saving_flag" value="">
        <div class="row saving red">
            <span class="bold" data-i18n="saving-throw">Saving Throws</span>
            <input class="flag" type="hidden" name="attr_npc_str_save_flag" value="0">
            <button type="roll" name="roll_npc_str_save" value="@{wtype}&{template:npc} @{npc_name_flag} {{rname=^{strength-save}}} {{mod=[[[[@{npc_str_save}]][STR SAVE]]]}} {{r1=[[@{d20}+[[@{npc_str_save}]][STR SAVE]]]}} @{rtype}+[[@{npc_str_save}]][STR SAVE]]]}} {{type=Save}}">
                <span data-i18n="str">Str</span>
                <span class="stat" name="attr_npc_str_save"></span>
            </button>
            <input class="flag" type="hidden" name="attr_npc_dex_save_flag" value="0">
            <button type="roll" name="roll_npc_dex_save" value="@{wtype}&{template:npc} @{npc_name_flag} {{rname=^{dexterity-save}}} {{mod=[[[[@{npc_dex_save}]][DEX SAVE]]]}} {{r1=[[@{d20}+[[@{npc_dex_save}]][DEX SAVE]]]}} @{rtype}+[[@{npc_dex_save}]][DEX SAVE]]]}} {{type=Save}}">
                <span data-i18n="dex">Dex</span>
                <span class="stat" name="attr_npc_dex_save"></span>
            </button>
            <input class="flag" type="hidden" name="attr_npc_con_save_flag" value="0">
            <button type="roll" name="roll_npc_con_save" value="@{wtype}&{template:npc} @{npc_name_flag} {{rname=^{constitution-save}}} {{mod=[[[[@{npc_con_save}]][CON SAVE]]]}} {{r1=[[@{d20}+[[@{npc_con_save}]][CON SAVE]]]}} @{rtype}+[[@{npc_con_save}]][CON SAVE]]]}} {{type=Save}}">
                <span data-i18n="con">Con</span>
                <span class="stat" name="attr_npc_con_save"></span>
            </button>
            <input class="flag" type="hidden" name="attr_npc_int_save_flag" value="0">
            <button type="roll" name="roll_npc_int_save" value="@{wtype}&{template:npc} @{npc_name_flag} {{rname=^{intelligence-save}}} {{mod=[[[[@{npc_int_save}]][INT SAVE]]]}} {{r1=[[@{d20}+[[@{npc_int_save}]][INT SAVE]]]}} @{rtype}+[[@{npc_int_save}]][INT SAVE]]]}} {{type=Save}}">
                <span data-i18n="int">Int</span>
                <span class="stat" name="attr_npc_int_save"></span>
            </button>
            <input class="flag" type="hidden" name="attr_npc_wis_save_flag" value="0">
            <button type="roll" name="roll_npc_wis_save" value="@{wtype}&{template:npc} @{npc_name_flag} {{rname=^{wisdom-save}}} {{mod=[[[[@{npc_wis_save}]][WIS SAVE]]]}} {{r1=[[@{d20}+[[@{npc_wis_save}]][WIS SAVE]]]}} @{rtype}+[[@{npc_wis_save}]][WIS SAVE]]]}} {{type=Save}}">
                <span data-i18n="wis">Wis</span>
                <span class="stat" name="attr_npc_wis_save"></span>
            </button>
            <input class="flag" type="hidden" name="attr_npc_cha_save_flag" value="0">
            <button type="roll" name="roll_npc_cha_save" value="@{wtype}&{template:npc} @{npc_name_flag} {{rname=^{charisma-save}}} {{mod=[[[[@{npc_cha_save}]][CHA SAVE]]]}} {{r1=[[@{d20}+[[@{npc_cha_save}]][CHA SAVE]]]}} @{rtype}+[[@{npc_cha_save}]][CHA SAVE]]]}} {{type=Save}}">
                <span data-i18n="cha">Cha</span>
                <span class="stat" name="attr_npc_cha_save"></span>
            </button>
        </div>
        <input class="flag" type="hidden" name="attr_npc_skills_flag" value="">
        <div class="row skills skills-list red" data-i18n-list="skills-list">
            <span class="bold" data-i18n="skills">Skills</span>
            <span data-i18n-list-item="acrobatics">
                <input class="flag" type="hidden" name="attr_npc_acrobatics_flag" value="0">
                <button type="roll" name="roll_npc_acrobatics" value="@{wtype}&{template:npc} @{npc_name_flag} {{rname=^{acrobatics}}} {{mod=@{npc_acrobatics}}} {{r1=[[@{d20}+@{npc_acrobatics}]]}} @{rtype}+@{npc_acrobatics}]]}} {{type=Skill}}">
                    <span data-i18n="acrobatics">Acrobatics</span>
                    <span class="stat" name="attr_npc_acrobatics"></span>
                </button>
            </span>
            <span data-i18n-list-item="animal_handling">
                <input class="flag" type="hidden" name="attr_npc_animal_handling_flag" value="0">
                <button type="roll" name="roll_npc_animal_handling" value="@{wtype}&{template:npc} @{npc_name_flag} {{rname=^{animal_handling}}} {{mod=@{npc_animal_handling}}} {{r1=[[@{d20}+@{npc_animal_handling}]]}} @{rtype}+@{npc_animal_handling}]]}} {{type=Skill}}">
                    <span data-i18n="animal_handling">Animal Handling</span>
                    <span class="stat" name="attr_npc_animal_handling"></span>
                </button>
            </span>
            <span data-i18n-list-item="arcana">
                <input class="flag" type="hidden" name="attr_npc_arcana_flag" value="0">
                <button type="roll" name="roll_npc_arcana" value="@{wtype}&{template:npc} @{npc_name_flag} {{rname=^{arcana}}} {{mod=@{npc_arcana}}} {{r1=[[@{d20}+@{npc_arcana}]]}} @{rtype}+@{npc_arcana}]]}} {{type=Skill}}">
                    <span data-i18n="arcana">Arcana</span>
                    <span class="stat" name="attr_npc_arcana"></span>
                </button>
            </span>
            <span data-i18n-list-item="athletics">
                <input class="flag" type="hidden" name="attr_npc_athletics_flag" value="0">
                <button type="roll" name="roll_npc_athletics" value="@{wtype}&{template:npc} @{npc_name_flag} {{rname=^{athletics}}} {{mod=@{npc_athletics}}} {{r1=[[@{d20}+@{npc_athletics}]]}} @{rtype}+@{npc_athletics}]]}} {{type=Skill}}">
                    <span data-i18n="athletics">Athletics</span>
                    <span class="stat" name="attr_npc_athletics"></span>
                </button>
            </span>
            <span data-i18n-list-item="deception">
                <input class="flag" type="hidden" name="attr_npc_deception_flag" value="0">
                <button type="roll" name="roll_npc_deception" value="@{wtype}&{template:npc} @{npc_name_flag} {{rname=^{deception}}} {{mod=@{npc_deception}}} {{r1=[[@{d20}+@{npc_deception}]]}} @{rtype}+@{npc_deception}]]}} {{type=Skill}}">
                    <span data-i18n="deception">Deception</span>
                    <span class="stat" name="attr_npc_deception"></span>
                </button>
            </span>
            <span data-i18n-list-item="history">
                <input class="flag" type="hidden" name="attr_npc_history_flag" value="0">
                <button type="roll" name="roll_npc_history" value="@{wtype}&{template:npc} @{npc_name_flag} {{rname=^{history}}} {{mod=@{npc_history}}} {{r1=[[@{d20}+@{npc_history}]]}} @{rtype}+@{npc_history}]]}} {{type=Skill}}">
                    <span data-i18n="history">History</span>
                    <span class="stat" name="attr_npc_history"></span>
                </button>
            </span>
            <span data-i18n-list-item="insight">
                <input class="flag" type="hidden" name="attr_npc_insight_flag" value="0">
                <button type="roll" name="roll_npc_insight" value="@{wtype}&{template:npc} @{npc_name_flag} {{rname=^{insight}}} {{mod=@{npc_insight}}} {{r1=[[@{d20}+@{npc_insight}]]}} @{rtype}+@{npc_insight}]]}} {{type=Skill}}">
                    <span data-i18n="insight">Insight</span>
                    <span class="stat" name="attr_npc_insight"></span>
                </button>
            </span>
            <span data-i18n-list-item="intimidation">
                <input class="flag" type="hidden" name="attr_npc_intimidation_flag" value="0">
                <button type="roll" name="roll_npc_intimidation" value="@{wtype}&{template:npc} @{npc_name_flag} {{rname=^{intimidation}}} {{mod=@{npc_intimidation}}} {{r1=[[@{d20}+@{npc_intimidation}]]}} @{rtype}+@{npc_intimidation}]]}} {{type=Skill}}">
                    <span data-i18n="intimidation">Intimidation</span>
                    <span class="stat" name="attr_npc_intimidation"></span>
                </button>
            </span>
            <span data-i18n-list-item="investigation">
                <input class="flag" type="hidden" name="attr_npc_investigation_flag" value="0">
                <button type="roll" name="roll_npc_investigation" value="@{wtype}&{template:npc} @{npc_name_flag} {{rname=^{investigation}}} {{mod=@{npc_investigation}}} {{r1=[[@{d20}+@{npc_investigation}]]}} @{rtype}+@{npc_investigation}]]}} {{type=Skill}}">
                    <span data-i18n="investigation">Investigation</span>
                    <span class="stat" name="attr_npc_investigation"></span>
                </button>
            </span>
            <span data-i18n-list-item="medicine">
                <input class="flag" type="hidden" name="attr_npc_medicine_flag" value="0">
                <button type="roll" name="roll_npc_medicine" value="@{wtype}&{template:npc} @{npc_name_flag} {{rname=^{medicine}}} {{mod=@{npc_medicine}}} {{r1=[[@{d20}+@{npc_medicine}]]}} @{rtype}+@{npc_medicine}]]}} {{type=Skill}}">
                    <span data-i18n="medicine">Medicine</span>
                    <span class="stat" name="attr_npc_medicine"></span>
                </button>
            </span>
            <span data-i18n-list-item="nature">
                <input class="flag" type="hidden" name="attr_npc_nature_flag" value="0">
                <button type="roll" name="roll_npc_nature" value="@{wtype}&{template:npc} @{npc_name_flag} {{rname=^{nature}}} {{mod=@{npc_nature}}} {{r1=[[@{d20}+@{npc_nature}]]}} @{rtype}+@{npc_nature}]]}} {{type=Skill}}">
                    <span data-i18n="nature">Nature</span>
                    <span class="stat" name="attr_npc_nature"></span>
                </button>
            </span>
            <span data-i18n-list-item="perception">
                <input class="flag" type="hidden" name="attr_npc_perception_flag" value="0">
                <button type="roll" name="roll_npc_perception" value="@{wtype}&{template:npc} @{npc_name_flag} {{rname=^{perception}}} {{mod=@{npc_perception}}} {{r1=[[@{d20}+@{npc_perception}]]}} @{rtype}+@{npc_perception}]]}} {{type=Skill}}">
                    <span data-i18n="perception">Perception</span>
                    <span class="stat" name="attr_npc_perception"></span>
                </button>
            </span>
            <span data-i18n-list-item="performance">
                <input class="flag" type="hidden" name="attr_npc_performance_flag" value="0">
                <button type="roll" name="roll_npc_performance" value="@{wtype}&{template:npc} @{npc_name_flag} {{rname=^{performance}}} {{mod=@{npc_performance}}} {{r1=[[@{d20}+@{npc_performance}]]}} @{rtype}+@{npc_performance}]]}} {{type=Skill}}">
                    <span data-i18n="performance">Performance</span>
                    <span class="stat" name="attr_npc_performance"></span>
                </button>
            </span>
            <span data-i18n-list-item="persuasion">
                <input class="flag" type="hidden" name="attr_npc_persuasion_flag" value="0">
                <button type="roll" name="roll_npc_persuasion" value="@{wtype}&{template:npc} @{npc_name_flag} {{rname=^{persuasion}}} {{mod=@{npc_persuasion}}} {{r1=[[@{d20}+@{npc_persuasion}]]}} @{rtype}+@{npc_persuasion}]]}} {{type=Skill}}">
                    <span data-i18n="persuasion">Persuasion</span>
                    <span class="stat" name="attr_npc_persuasion"></span>
                </button>
            </span>
            <span data-i18n-list-item="religion">
                <input class="flag" type="hidden" name="attr_npc_religion_flag" value="0">
                <button type="roll" name="roll_npc_religion" value="@{wtype}&{template:npc} @{npc_name_flag} {{rname=^{religion}}} {{mod=@{npc_religion}}} {{r1=[[@{d20}+@{npc_religion}]]}} @{rtype}+@{npc_religion}]]}} {{type=Skill}}">
                    <span data-i18n="religion">Religion</span>
                    <span class="stat" name="attr_npc_religion"></span>
                </button>
            </span>
            <span data-i18n-list-item="sleight_of_hand">
                <input class="flag" type="hidden" name="attr_npc_sleight_of_hand_flag" value="0">
                <button type="roll" name="roll_npc_sleight_of_hand" value="@{wtype}&{template:npc} @{npc_name_flag} {{rname=^{sleight_of_hand}}} {{mod=@{npc_sleight_of_hand}}} {{r1=[[@{d20}+@{npc_sleight_of_hand}]]}} @{rtype}+@{npc_sleight_of_hand}]]}} {{type=Skill}}">
                    <span data-i18n="sleight_of_hand">Sleight of Hand</span>
                    <span class="stat" name="attr_npc_sleight_of_hand"></span>
                </button>
            </span>
            <span data-i18n-list-item="stealth">
                <input class="flag" type="hidden" name="attr_npc_stealth_flag" value="0">
                <button type="roll" name="roll_npc_stealth" value="@{wtype}&{template:npc} @{npc_name_flag} {{rname=^{stealth}}} {{mod=@{npc_stealth}}} {{r1=[[@{d20}+@{npc_stealth}]]}} @{rtype}+@{npc_stealth}]]}} {{type=Skill}}">
                    <span data-i18n="stealth">Stealth</span>
                    <span class="stat" name="attr_npc_stealth"></span>
                </button>
            </span>
            <span data-i18n-list-item="survival">
                <input class="flag" type="hidden" name="attr_npc_survival_flag" value="0">
                <button type="roll" name="roll_npc_survival" value="@{wtype}&{template:npc} @{npc_name_flag} {{rname=^{survival}}} {{mod=@{npc_survival}}} {{r1=[[@{d20}+@{npc_survival}]]}} @{rtype}+@{npc_survival}]]}} {{type=Skill}}">
                    <span data-i18n="survival">Survival</span>
                    <span class="stat" name="attr_npc_survival"></span>
                </button>
            </span>
        </div>
        <input class="flag" type="hidden" name="attr_npc_vulnerabilities">
        <div class="row status vulnerabilities red">
            <span class="bold" data-i18n="dmg-vuln">Damage Vulnerabilities</span>
            <span class="info" name="attr_npc_vulnerabilities"></span>
        </div>
        <input class="flag" type="hidden" name="attr_npc_resistances">
        <div class="row status resistances red">
            <span class="bold" data-i18n="dmg-res">Damage Resistances</span>
            <span class="info" name="attr_npc_resistances"></span>
        </div>
        <input class="flag" type="hidden" name="attr_npc_immunities">
        <div class="row status immunities red">
            <span class="bold" data-i18n="dmg-imm">Damage Immunities</span>
            <span class="info" name="attr_npc_immunities"></span>
        </div>
        <input class="flag" type="hidden" name="attr_npc_condition_immunities">
        <div class="row status condition_immunities red">
            <span class="bold" data-i18n="cond-imm">Condition Immunities</span>
            <span class="info" name="attr_npc_condition_immunities"></span>
        </div>
        <div class="row senses red">
            <span class="bold" data-i18n="senses">Senses</span>
            <span class="info" name="attr_npc_senses"></span>
        </div>
        <div class="row languages red">
            <span class="bold" data-i18n="langs">Languages</span>
            <span class="info languages" name="attr_npc_languages" value="—"></span>
        </div>
        <div class="row red">
            <span class="bold" data-i18n="challenge">Challenge</span>
            <span class="num" name="attr_npc_challenge"></span>
            <span class="parens xp" name="attr_npc_xp"></span>
        </div>
        <div class="triangle"></div>
        <div class="row traits">
            <fieldset class="repeating_npctrait">
                <div class="trait">
                    <input type="text" name="attr_name" placeholder="False Appearance." data-i18n-placeholder="npc-trait-name-place">
                    <textarea name="attr_desc" placeholder="If the dragon fails..." data-i18n-placeholder="npc-trait-desc-place"></textarea>
                </div>
            </fieldset>
        </div>
    </div>
    <div class="actions_container"></div>
        <input class="dflag" type="hidden" name="attr_dflag" value="pick">
        <div class="row actions">
            <div class="row actiontitle" style="position: relative;">
                <span class="title red" data-i18n="actions">Actions</span>
            </div>
            <fieldset class="repeating_npcaction">
                <div class="action">
                    <input class="npc_options-flag" type="checkbox" name="attr_npc_options-flag" checked="checked"><span>y</span>
                    <div class="npc_options">
                        <div class="row">
                            <span data-i18n="name:-u">NAME:</span>
                            <input type="text" name="attr_name">
                        </div>
                        <div class="row">
                            <input type="checkbox" name="attr_attack_flag" value="on">
                            <span data-i18n="attack-u">ATTACK</span>
                        </div>
                        <input type="hidden" class="attack_options" name="attr_attack_flag" value="0">
                        <div class="row attack_option">
                            <span data-i18n="type:-u">TYPE:</span>
                            <select name="attr_attack_type">
                                <option value="Melee" data-i18n="melee">Melee</option>
                                <option value="Ranged" data-i18n="ranged">Ranged</option>
                            </select>
                            <span style="margin-left: 15px;" data-i18n="range-reach:-u">RANGE/REACH:</span>
                            <input type="text" name="attr_attack_range" placeholder="5 ft." style="width: 100px;" data-i18n-placeholder="range-reach-place">
                        </div>
                        <div class="row attack_option">
                            <span data-i18n="to-hit:-u">TO HIT:</span>
                            <input type="text" name="attr_attack_tohit" value="0" placeholder="5" style="width: 30px;">
                            <span style="margin-left: 15px;" data-i18n="target:-u">TARGET:</span>
                            <input type="text" name="attr_attack_target" placeholder="One target" style="width: 100px;" data-i18n-placeholder="to-hit-place">
                        </div>
                        <input type="hidden" name="attr_damage_flag">
                        <div class="row attack_option">
                            <span data-i18n="on-hit:-u">ON HIT:</span>
                            <input type="text" name="attr_attack_damage" placeholder="1d10" style="width: 65px;">
                            <input type="text" name="attr_attack_damagetype" placeholder="slashing" style="width: 100px;" data-i18n-placeholder="on-hit-place">
                            <input type="hidden" name="attr_attack_crit">
                        </div>
                        <div class="row attack_option">
                            <span data-i18n="on-hit2:-u">ON HIT 2:</span>
                            <input type="text" name="attr_attack_damage2" placeholder="2d6+5" style="width: 65px;">
                            <input type="text" name="attr_attack_damagetype2" placeholder="fire" style="width: 100px;" data-i18n-placeholder="on-hit-2-place">
                            <input type="hidden" name="attr_attack_crit2">
                        </div>
                        <div class="row attack_option">
                            <span data-i18n="desc:-u">DESCRIPTION:</span>
                            <select name="attr_show_desc">
                                <option value="@{description}" data-i18n="show">Show</option>
                                <option value=" " data-i18n="hide">Hide</option>
                            </select>
                        </div>
                        <div class="row">
                            <textarea name="attr_description"></textarea>
                        </div>
                    </div>
                    <div class="display">
                        <button class="pick" type="roll" name="roll_npc_action" value="@{rollbase}">
                            <div class="row wide">
                                <span class="bold wide" name="attr_name"></span>
                            </div>
                            <input class="attack_options" type="hidden" name="attr_attack_flag">
                            <div class="row attack attack_option">
                                <span class="italics" name="attr_attack_type"></span><span class="italics"> Weapon Attack: </span><span name="attr_attack_tohitrange">
                            </div>
                            <div class="row attack attack_option">
                                <span class="italics" style="font-size: 13px; font-weight: normal; vertical-align: middle;" data-i18n="hit:">Hit: </span><span name="attr_attack_onhit" style="vertical-align: middle;"></span>
                            </div>
                            <span class="description" name="attr_description"></span>
                        </button>
                    </div>
                    <input type="hidden" name="attr_rollbase">
                    <button type="roll" style="display: none;" name="roll_npc_dmg" value="@{wtype}&{template:npcdmg} @{damage_flag} {{dmg1=[[@{attack_damage}+0]]}} {{dmg1type=@{attack_damagetype}}} {{dmg2=[[@{attack_damage2}+0]]}} {{dmg2type=@{attack_damagetype2}}}"></button>
                    <button type="roll" style="display: none;" name="roll_npc_crit" value="@{wtype}&{template:npcdmg} @{damage_flag} {{crit=1}} {{dmg1=[[@{attack_damage}+0]]}} {{dmg1type=@{attack_damagetype}}} {{dmg2=[[@{attack_damage2}+0]]}} {{dmg2type=@{attack_damagetype2}}} {{crit1=[[@{attack_crit}+0]]}} {{crit2=[[@{attack_crit2}+0]]}}"></button>
                </div>
            </fieldset>
        </div>
        <input class="reaction_flag" type="hidden" name="attr_npcreactionsflag">
        <div class="row actions reaction">
            <div class="row actiontitle">
                <span class="title red" data-i18n="reactions">Reactions</span>
            </div>
            <fieldset class="repeating_npcreaction">
                <div class="trait">
                    <input type="text" name="attr_name" placeholder="Parry." data-i18n-placeholder="npc-repeating-name-place">
                    <textarea name="attr_desc" placeholder="The creature adds 2 to its AC against..." data-i18n-placeholder="npc-repeating-desc-place"></textarea>
                </div>  
            </fieldset>
        </div>
        <input class="legendary_flag" type="hidden" name="attr_npc_legendary_actions" value="0">
        <div class="row actions legendary">
            <div class="row actiontitle">
                <span class="title red" data-i18n="leg-actions">Legendary Actions</span>
            </div>
            <div class="row">
                <div class="legendaryactions" data-i18n="leg-actions-desc">The <span name="attr_npc_name"></span> can take <span name="attr_npc_legendary_actions"></span> legendary actions, choosing from the options below. Only one legendary option can be used at a time and only at the end of another creature's turn. The <span name="attr_npc_name"></span> regains spent legendary actions at the start of its turn.</div>
            </div>
            <fieldset class="repeating_npcaction-l">
                <div class="action">
                    <input class="npc_options-flag" type="checkbox" name="attr_npc_options-flag" checked="checked"><span>y</span>
                    <div class="npc_options">
                        <div class="row">
                            <span data-i18n="name:-u">NAME:</span>
                            <input type="text" name="attr_name">
                        </div>
                        <div class="row">
                            <input type="checkbox" name="attr_attack_flag" value="on">
                            <span data-i18n="attack-u">ATTACK</span>
                        </div>
                        <input type="hidden" class="attack_options" name="attr_attack_flag" value="0">
                        <div class="row attack_option">
                            <span data-i18n="type:-u">TYPE:</span>
                            <select name="attr_attack_type">
                                <option value="Melee" data-i18n="melee">Melee</option>
                                <option value="Ranged" data-i18n="ranged">Ranged</option>
                            </select>
                            <span style="margin-left: 15px;" data-i18n="range-reach:-u">RANGE/REACH:</span>
                            <input type="text" name="attr_attack_range" placeholder="5 ft." style="width: 100px;" data-i18n-placeholder="range-reach-place">
                        </div>
                        <div class="row attack_option">
                            <span data-i18n="to-hit:-u">TO HIT:</span>
                            <input type="text" name="attr_attack_tohit" value="0" placeholder="5" style="width: 30px;">
                            <span style="margin-left: 15px;" data-i18n="target:-u">TARGET:</span>
                            <input type="text" name="attr_attack_target" placeholder="One target" style="width: 100px;" data-i18n-placeholder="to-hit-place">
                        </div>
                        <input type="hidden" name="attr_damage_flag">
                        <div class="row attack_option">
                            <span data-i18n="on-hit:-u">ON HIT:</span>
                            <input type="text" name="attr_attack_damage" placeholder="1d10" style="width: 65px;">
                            <input type="text" name="attr_attack_damagetype" placeholder="slashing" style="width: 100px;" data-i18n-placeholder="on-hit-place">
                            <input type="hidden" name="attr_attack_crit">
                        </div>
                        <div class="row attack_option">
                            <span data-i18n="on-hit2:-u">ON HIT 2:</span>
                            <input type="text" name="attr_attack_damage2" placeholder="2d6+5" style="width: 65px;">
                            <input type="text" name="attr_attack_damagetype2" placeholder="fire" style="width: 100px;" data-i18n-placeholder="on-hit-2-place">
                            <input type="hidden" name="attr_attack_crit2">
                        </div>
                        <div class="row attack_option">
                            <span data-i18n="desc:-u">DESCRIPTION:</span>
                            <select name="attr_show_desc">
                                <option value="@{description}" data-i18n="show">Show</option>
                                <option value=" " data-i18n="hide">Hide</option>
                            </select>
                        </div>
                        <div class="row">
                            <textarea name="attr_description"></textarea>
                        </div>
                    </div>
                    <div class="display">
                        <button class="pick" type="roll" name="roll_npc_action" value="@{rollbase}">
                            <div class="row wide">
                                <span class="bold wide" name="attr_name"></span>
                            </div>
                            <input class="attack_options" type="hidden" name="attr_attack_flag">
                            <div class="row attack attack_option">
                                <span class="italics" name="attr_attack_type"></span><span class="italics"> Weapon Attack: </span><span name="attr_attack_tohitrange">
                            </div>
                            <div class="row attack attack_option">
                                <span class="italics" style="font-size: 13px; font-weight: normal; vertical-align: middle;" data-i18n="hit:">Hit: </span><span name="attr_attack_onhit" style="vertical-align: middle;"></span>
                            </div>
                            <span class="description" name="attr_description"></span>
                        </button>
                    </div>
                    <input type="hidden" name="attr_rollbase">
                    <button type="roll" style="display: none;" name="roll_npc_dmg" value="@{wtype}&{template:npcdmg} @{damage_flag} {{dmg1=[[@{attack_damage}+0]]}} {{dmg1type=@{attack_damagetype}}} {{dmg2=[[@{attack_damage2}+0]]}} {{dmg2type=@{attack_damagetype2}}}"></button>
                    <button type="roll" style="display: none;" name="roll_npc_crit" value="@{wtype}&{template:npcdmg} @{damage_flag} {{crit=1}} {{dmg1=[[@{attack_damage}+0]]}} {{dmg1type=@{attack_damagetype}}} {{dmg2=[[@{attack_damage2}+0]]}} {{dmg2type=@{attack_damagetype2}}} {{crit1=[[@{attack_crit}+0]]}} {{crit2=[[@{attack_crit2}+0]]}}"></button>
                </div>
            </fieldset>
        </div>
        <input class="npcspell_flag" type="hidden" name="attr_npcspell_flag">
        <div class="row actions npcspell spells">
            <div class="row actiontitle">
                <span class="title red" style="font-weight: normal; text-align: left;" data-i18n="spells">Spells</span>
            </div>
            <div class="warning"><span>THIS SECTION IS NOW NO LONGER SUPPORTED. PLEASE TRANSFER ANY SPELLS LISTED HERE INTO THE NEW SPELLS BY LEVEL SECTION, AVAILABLE AFTER SELECTING THE 'SPELLCASTING NPC' OPTION FROM THE NPC OPTIONS ABOVE. FOR MODULE USERS, THIS SHEET WILL BE UPDATED IN AN UPCOMING PATCH.</span></div>
            <div class="spell-container">
                <fieldset class="repeating_spell-npc">
                    <div class="spell">
                        <input class="options-flag" type="checkbox" name="attr_options-flag" checked="checked"><span>y</span>
                        <div class="options">
                            <div class="row">
                                <span data-i18n="name:-u">NAME:</span>
                                <input type="text" name="attr_spellname">
                                <input type="checkbox" name="attr_spellprepared" value="1" checked="checked">
                                <span data-i18n="prep-u">PREP</span>
                            </div>
                            <div class="row">
                                <span data-i18n="school:-u">SCHOOL:</span>
                                <select name="attr_spellschool">
                                    <option value="abjuration" data-i18n="abjuration">Abjuration</option>
                                    <option value="conjuration" data-i18n="conjuration">Conjuration</option>
                                    <option value="divination" data-i18n="divination">Divination</option>
                                    <option value="enchantment" data-i18n="enchantment">Enchantment</option>
                                    <option value="evocation" data-i18n="evocation">Evocation</option>
                                    <option value="illusion" data-i18n="illusion">Illusion</option>
                                    <option value="necromancy" data-i18n="necromancy">Necromancy</option>
                                    <option value="transmutation" data-i18n="transmutation">Transmutation</option>
                                </select>
                                <input type="checkbox" name="attr_spellritual" value="{{ritual=1}}">
                                <span data-i18n="ritual-u">RITUAL</span>
                            </div>
                            <div class="row">
                                <span data-i18n="casting-time:-u">CASTING TIME:</span>
                                <input type="text" name="attr_spellcastingtime">
                            </div>
                            <div class="row">
                                <span data-i18n="range:-u">RANGE:</span>
                                <input type="text" name="attr_spellrange">
                            </div>
                            <div class="row">
                                <span data-i18n="target:-u">TARGET:</span>
                                <input type="text" name="attr_spelltarget">
                            </div>
                            <input type="hidden" name="attr_spellcomp">
                            <div class="row">
                                <span data-i18n="components:-u">COMPONENTS:</span>
                                <input type="checkbox" name="attr_spellcomp_v" value="{{v=1}}" checked="checked">
                                <span data-i18n="spell-component-verbal">V</span>
                                <input type="checkbox" name="attr_spellcomp_s" value="{{s=1}}" checked="checked">
                                <span data-i18n="spell-component-somatic">S</span>
                                <input type="checkbox" name="attr_spellcomp_m" value="{{m=1}}" checked="checked">
                                <span data-i18n="spell-component-material">M</span>
                                <input type="text" name="attr_spellcomp_materials" style="margin-left: 17px;" placeholder="ruby dust worth 50gp" data-i18n-placeholder="ruby-dust-place">
                            </div>
                            <div class="row">
                                <input type="checkbox" name="attr_spellconcentration" value="{{concentration=1}}">
                                <span data-i18n="concentration-u">CONCENTRATION</span>
                            </div>
                            <div class="row">
                                <span data-i18n="duration:-u">DURATION:</span>
                                <input type="text" name="attr_spellduration">
                            </div>
                            <div class="row">
                                <span data-i18n="innate:-u">INNATE:</span>
                                <input type="text" name="attr_innate" placeholder="1/day" value="">
                            </div>
                            <div class="row">
                                <span data-i18n="output:-u">OUTPUT:</span>
                                <select name="attr_spelloutput">
                                    <option value="SPELLCARD" data-i18n="spellcard-u">SPELLCARD</option>
                                    <option value="ATTACK" data-i18n="attack-u">ATTACK</option>
                                </select>
                            </div>
                            <input type="hidden" class="spellattackinfoflag" name="attr_spelloutput">
                            <div class="spellattackinfo">
                                <div class="row">
                                    <span data-i18n="spell-atk:-u">SPELL ATTACK:</span>
                                    <select name="attr_spellattack">
                                        <option value="None" data-i18n="none">None</option>
                                        <option value="Melee" data-i18n="melee">Melee</option>
                                        <option value="Melee" data-i18n="ranged">Ranged</option>
                                    </select>
                                </div>
                                <div class="row">
                                    <span data-i18n="dmg:-u">DAMAGE:</span>
                                    <input type="text" name="attr_spelldamage" style="width: 50px;">
                                    <span data-i18n="type:-u">TYPE:</span>
                                    <input type="text" name="attr_spelldamagetype" style="width: 103px;">
                                </div>
                                <div class="row">
                                    <span data-i18n="dmg2:-u">DAMAGE2:</span>
                                    <input type="text" name="attr_spelldamage2" style="width: 45px;">
                                    <span data-i18n="type:-u">TYPE:</span>
                                    <input type="text" name="attr_spelldamagetype2" style="width: 103px;">
                                </div>
                                <div class="row">
                                    <span data-i18n="healing:-u">HEALING:</span>
                                    <input type="text" name="attr_spellhealing" style="width: 45px;">
                                </div>
                                <div class="row">
                                    <input type="checkbox" name="attr_spelldmgmod" value="Yes">
                                    <span data-i18n="add-ability-mod-u">ADD ABILITY MOD TO DAMAGE OR HEALING</span>
                                </div>
                                <div class="row">
                                    <span data-i18n="saving-throw:-u">SAVING THROW:</span>
                                    <select name="attr_spellsave">
                                        <option value="" selected="selected" data-i18n="none-u">NONE</option>
                                        <option value="Strength" data-i18n="str-u">STR</option>
                                        <option value="Dexterity" data-i18n="dex-u">DEX</option>
                                        <option value="Constitution" data-i18n="con-u">CON</option>
                                        <option value="Intelligence" data-i18n="int-u">INT</option>
                                        <option value="Wisdom" data-i18n="wis-u">WIS</option>
                                        <option value="Charisma" data-i18n="cha-u">CHA</option>
                                    </select>
                                    <span data-i18n="effect:-u">EFFECT:</span>
                                    <input type="text" name="attr_spellsavesuccess" style="width: 78px;" placeholder="Half damage" data-i18n-placeholder="npc-atk-effect-place">
                                </div>
                                <div class="row">
                                    <span data-i18n="at-higher-lvl-dmg:-u">HIGHER LVL CAST DMG:</span>
                                    <input type="text" name="attr_spellhldie" placeholder="1" style="width: 15px; text-align: right;">
                                    <select name="attr_spellhldietype">
                                        <option value="" selected="selected" data-i18n="none-u">NONE</option>
                                        <option value="d4">d4</option>
                                        <option value="d6">d6</option>
                                        <option value="d8">d8</option>
                                        <option value="d10">d10</option>
                                        <option value="d12">d12</option>
                                        <option value="d20">d20</option>
                                    </select>
                                    <span>+</span>
                                    <input type="text" name="attr_spellhlbonus" placeholder="0" style="width: 15px; text-align: center;">
                                </div>
                                <div class="row">
                                    <span data-i18n="include_spell_desc:-u">INCLUDE SPELL DESCRIPTION IN ATTACK:</span>
                                    <select name="attr_includedesc">
                                        <option value="on" data-i18n="on">On</option>
                                        <option value="off" selected="selected" data-i18n="off">Off</option>
                                    </select>
                                </div>
                            </div>
                            <div class="row">
                                <span data-i18n="desc:-u">DESCRIPTION:</span>
                            </div>
                            <div class="row">
                                <textarea name="attr_spelldescription"></textarea>
                            </div>
                            <div class="row">
                                <span data-i18n="at-higher-lvl:-u">AT HIGHER LEVELS:</span>
                            </div>
                            <div class="row">
                                <textarea name="attr_spellathigherlevels" style="height: 36px; min-height: 36px;"></textarea>
                            </div>
                            <input type="hidden" name="attr_spellattackid">
                            <input type="hidden" name="attr_spelllevel">
                            <input type="hidden" name="attr_rollbase">
                        </div>
                        <div class="display">
                            <input type="hidden" name="attr_rollcontent" value="@{wtype}&{template:spell} {{level=@{spellschool} @{spelllevel}}}  {{name=@{spellname}}} {{castingtime=@{spellcastingtime}}} {{range=@{spellrange}}} {{target=@{spelltarget}}} @{spellcomp_v} @{spellcomp_s} @{spellcomp_m} {{material=@{spellcomp_materials}}} {{duration=@{spellduration}}} {{description=@{spelldescription}}} {{athigherlevels=@{spellathigherlevels}}} @{spellritual} {{innate=@{innate}}} @{spellconcentration} @{charname_output}">
                            <button class="spellcard" type="roll" name="roll_spell" value="@{rollcontent}">
                                <input type="hidden" name="attr_spellprepared"><span class="prep"></span>
                                <span class="spellname" name="attr_spellname"></span>
                            </button>
                            <input type="hidden" class="spellritual" name="attr_spellritual" value="0">
                            <input type="hidden" class="spellconcentration" name="attr_spellconcentration" value="0">
                            <span class="spellritual">R</span>
                            <span class="spellconcentration">C</span>
                        </div>
                    </div>
                </fieldset>
            </div>
        </div>
</div>


<div class="container pc">

<input class="tab-button core" type="radio" name="attr_tab" value="core" checked="checked"><span data-i18n="core-u">CORE</span>
<input class="tab-button bio" type="radio" name="attr_tab" value="bio"><span data-i18n="bio-u">BIO</span>
<input class="tab-button spells" type="radio" name="attr_tab" value="spells"><span data-i18n="spells-u">SPELLS</span>
<input class="tab-button options" type="radio" name="attr_tab" value="options"><span style="font-family: pictos">y</span>

<div class="page core">
    <div class="header">
        <div class="name-container">
            <img src="https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/5th%20Edition%20OGL%20by%20Roll20/images/srd5_360.png" style="padding-bottom: 5px;">
            <input type="text" name="attr_character_name" style="width: 100%;">
            <span class="label" data-i18n="char-name-u">CHARACTER NAME</span>
        </div>
        <div class="header-info">
            <div class="top">
                <div class="hlabel-container">
                    <input class="flag" type="hidden" name="attr_custom_class" value="0">
                    <input class="showing" type="text" name="attr_cust_class" value="@{cust_classname}" disabled="true" style="width: 64px; height: 28px; padding-top: 10px;">
                    <select class="hiding class" name="attr_class">
                        <option value="" data-i18n="choose">Choose</option>
                        <option value="Barbarian" data-i18n="barbarian">Barbarian</option>
                        <option value="Bard" data-i18n="bard">Bard</option>
                        <option value="Cleric" data-i18n="cleric">Cleric</option>
                        <option value="Druid" data-i18n="druid">Druid</option>
                        <option value="Fighter" data-i18n="fighter">Fighter</option>
                        <option value="Monk" data-i18n="monk">Monk</option>
                        <option value="Paladin" data-i18n="paladin">Paladin</option>
                        <option value="Ranger" data-i18n="ranger">Ranger</option>
                        <option value="Rogue" data-i18n="rogue">Rogue</option>
                        <option value="Sorcerer" data-i18n="sorcerer">Sorcerer</option>
                        <option value="Warlock" data-i18n="warlock">Warlock</option>
                        <option value="Wizard" data-i18n="wizard">Wizard</option>
                    </select>
                    <input type="number" class="class-level" name="attr_base_level" value="1">
                    <span class="label" data-i18n="class-level-u">CLASS & LEVEL</span>
                </div>
                <div class="hlabel-container multiclass-container">
                    <input class="flag" type="hidden" name="attr_multiclass1_flag" value="0">
                    <span class="hiding multiclass-display"></span>
                    <span class="hiding multiclass-display-level"></span>
                    <span class="showing multiclass-display" name="attr_multiclass1" data-i18n-dynamic></span>
                    <span class="showing multiclass-display-level" name="attr_multiclass1_lvl"></span>
                </div>
                <div class="hlabel-container multiclass-container">
                    <input class="flag" type="hidden" name="attr_multiclass2_flag" value="0">
                    <span class="hiding multiclass-display"></span>
                    <span class="hiding multiclass-display-level"></span>
                    <span class="showing multiclass-display" name="attr_multiclass2" data-i18n-dynamic></span>
                    <span class="showing multiclass-display-level" name="attr_multiclass2_lvl"></span>
                </div>
                <div class="hlabel-container multiclass-container">
                    <input class="flag" type="hidden" name="attr_multiclass3_flag" value="0">
                    <span class="hiding multiclass-display"></span>
                    <span class="hiding multiclass-display-level"></span>
                    <span class="showing multiclass-display" name="attr_multiclass3" data-i18n-dynamic></span>
                    <span class="showing multiclass-display-level" name="attr_multiclass3_lvl"></span>
                </div>
                <div class="hlabel-container">
                    <input type="text" name="attr_background" style="width: 122px;">
                    <span class="label" data-i18n="background-u">BACKGROUND</span>
                </div>
            </div>
            <div class="bottom">
                <div class="hlabel-container">
                    <input type="text" name="attr_race">
                    <span class="label" data-i18n="race-u">RACE</span>
                </div>
                <div class="hlabel-container">
                    <input type="text" name="attr_alignment">
                    <span class="label" data-i18n="alignment-u">ALIGNMENT</span>
                </div>
                <div class="hlabel-container">
                    <input type="text" name="attr_experience">
                    <span class="label" data-i18n="exp-pts-u">EXPERIENCE POINTS</span>
                </div>
            </div>
        </div>
    </div>
    <div class="body">
        <div class="col col1">
            <div class="attributes-container" style="margin-top: 10px;">
                <div class="attr-container">
                    <button type="roll" name="roll_strength" value="@{wtype}&{template:simple} {{rname=^{strength-u}}} {{mod=@{strength_mod}@{jack_bonus}}} {{r1=[[@{d20}+@{strength_mod}@{jack_attr}[STR]]]}} @{rtype}+@{strength_mod}@{jack_attr}[STR]]]}} @{charname_output}" data-i18n="strength-u">STRENGTH</button>
                    <span class="attr" name="attr_strength_mod" title="@{strength_mod}">0</span>
                    <div class="attr-mod">
                        <input class="baseattr" type="text" name="attr_strength_base" title="@{strength}" value="10">
                        <input type="hidden" name="attr_strength" value="10">
                        <input class="attr-flag" type="hidden" name="attr_strength_flag" value="0">
                        <span class="finalattr" name="attr_strength">
                    </div>
                </div>
                <div class="attr-container">
                    <button type="roll" name="roll_dexterity" value="@{wtype}&{template:simple} {{rname=^{dexterity-u}}} {{mod=@{dexterity_mod}@{jack_bonus}}} {{r1=[[@{d20}+@{dexterity_mod}@{jack_attr}[DEX]]]}} @{rtype}+@{dexterity_mod}@{jack_attr}[DEX]]]}} @{charname_output}" data-i18n="dexterity-u">DEXTERITY</button>
                    <span class="attr" name="attr_dexterity_mod" title="@{dexterity_mod}">0</span>
                    <div class="attr-mod">
                        <input class="baseattr" type="text" name="attr_dexterity_base" title="@{dexterity}" value="10">
                        <input type="hidden" name="attr_dexterity" value="10">
                        <input class="attr-flag" type="hidden" name="attr_dexterity_flag" value="0">
                        <span class="finalattr" name="attr_dexterity">
                    </div>
                </div>
                <div class="attr-container">
                    <button type="roll" name="roll_constitution" value="@{wtype}&{template:simple} {{rname=^{constitution-u}}} {{mod=@{constitution_mod}@{jack_bonus}}} {{r1=[[@{d20}+@{constitution_mod}@{jack_attr}[CON]]]}} @{rtype}+@{constitution_mod}@{jack_attr}[CON]]]}} @{charname_output}" data-i18n="constitution-u">CONSTITUTION</button>
                    <span class="attr" name="attr_constitution_mod" title="@{constitution_mod}">0</span>
                    <div class="attr-mod">
                        <input class="baseattr" type="text" name="attr_constitution_base" title="@{constitution}" value="10">
                        <input type="hidden" name="attr_constitution" value="10">
                        <input class="attr-flag" type="hidden" name="attr_constitution_flag" value="0">
                        <span class="finalattr" name="attr_constitution">
                    </div>
                </div>
                <div class="attr-container">
                    <button type="roll" name="roll_intelligence" value="@{wtype}&{template:simple} {{rname=^{intelligence-u}}} {{mod=@{intelligence_mod}@{jack_bonus}}} {{r1=[[@{d20}+@{intelligence_mod}@{jack_attr}[INT]]]}} @{rtype}+@{intelligence_mod}@{jack_attr}[INT]]]}} @{charname_output}" data-i18n="intelligence-u">INTELLIGENCE</button>
                    <span class="attr" name="attr_intelligence_mod" title="@{intelligence_mod}">0</span>
                    <div class="attr-mod">
                        <input class="baseattr" type="text" name="attr_intelligence_base" title="@{intelligence}" value="10">
                        <input type="hidden" name="attr_intelligence" value="10">
                        <input class="attr-flag" type="hidden" name="attr_intelligence_flag" value="0">
                        <span class="finalattr" name="attr_intelligence">
                    </div>
                </div>
                <div class="attr-container">
                    <button type="roll" name="roll_wisdom" value="@{wtype}&{template:simple} {{rname=^{wisdom-u}}} {{mod=@{wisdom_mod}@{jack_bonus}}} {{r1=[[@{d20}+@{wisdom_mod}@{jack_attr}[WIS]]]}} @{rtype}+@{wisdom_mod}@{jack_attr}[WIS]]]}} @{charname_output}" data-i18n="wisdom-u">WISDOM</button>
                    <span class="attr" name="attr_wisdom_mod" title="@{wisdom_mod}">0</span>
                    <div class="attr-mod">
                        <input class="baseattr" type="text" name="attr_wisdom_base" title="@{wisdom}" value="10">
                        <input type="hidden" name="attr_wisdom" value="10">
                        <input class="attr-flag" type="hidden" name="attr_wisdom_flag" value="0">
                        <span class="finalattr" name="attr_wisdom">
                    </div>
                </div>
                <div class="attr-container">
                    <button type="roll" name="roll_charisma" value="@{wtype}&{template:simple} {{rname=^{charisma-u}}} {{mod=@{charisma_mod}@{jack_bonus}}} {{r1=[[@{d20}+@{charisma_mod}@{jack_attr}[CHA]]]}} @{rtype}+@{charisma_mod}@{jack_attr}[CHA]]]}} @{charname_output}" data-i18n="charisma-u">CHARISMA</button>
                    <span class="attr" name="attr_charisma_mod" title="@{charisma_mod}">0</span>
                    <div class="attr-mod">
                        <input class="baseattr" type="text" name="attr_charisma_base" title="@{charisma}" value="10">
                        <input type="hidden" name="attr_charisma" value="10">
                        <input class="attr-flag" type="hidden" name="attr_charisma_flag" value="0">
                        <span class="finalattr" name="attr_charisma">
                    </div>
                </div>
            </div>
            <div class="skills-saves-container">
                <div class="insp-prof-container">
                    <div class="value">
                        <input type="checkbox" name="attr_inspiration"><span></span>
                    </div>
                    <div class="label">
                        <span data-i18n="inspiration-u">INSPIRATION</span>
                    </div>
                </div>
                <div class="insp-prof-container">
                    <div class="value">
                        <span name="attr_pb" title="@{pb}"></span>
                    </div>
                    <div class="label">
                        <span data-i18n="prof-bonus-u">PROFICIENCY BONUS</span>
                    </div>
                </div>
                <div class="saving-throw-container">
                    <div class="saving-throw">
                        <input type="checkbox" name="attr_strength_save_prof" title="@{strength_save_prof}" value="(@{pb})">
                        <span name="attr_strength_save_bonus" title="@{strength_save_bonus}">0</span>
                        <button type="roll" name="roll_strength_save" value="@{wtype}&{template:simple} {{rname=^{strength-save-u}}} {{mod=@{strength_save_bonus}}} {{r1=[[@{d20}+@{strength_save_bonus}@{pbd_safe}]]}} @{rtype}+@{strength_save_bonus}@{pbd_safe}]]}} @{global_save_mod} @{charname_output}" data-i18n="strength">Strength</button>
                    </div>
                    <div class="saving-throw">
                        <input type="checkbox" name="attr_dexterity_save_prof" title="@{dexterity_save_prof}" value="(@{pb})">
                        <span name="attr_dexterity_save_bonus" title="@{dexterity_save_bonus}">0</span>
                        <button type="roll" name="roll_dexterity_save" value="@{wtype}&{template:simple} {{rname=^{dexterity-save-u}}} {{mod=@{dexterity_save_bonus}}} {{r1=[[@{d20}+@{dexterity_save_bonus}@{pbd_safe}]]}} @{rtype}+@{dexterity_save_bonus}@{pbd_safe}]]}} @{global_save_mod} @{charname_output}" data-i18n="dexterity">Dexterity</button>
                    </div>
                    <div class="saving-throw">
                        <input type="checkbox" name="attr_constitution_save_prof" title="@{constitution_save_prof}" value="(@{pb})">
                        <span name="attr_constitution_save_bonus" title="@{constitution_save_bonus}">0</span>
                        <button type="roll" name="roll_constitution_save" value="@{wtype}&{template:simple} {{rname=^{constitution-save-u}}} {{mod=@{constitution_save_bonus}}} {{r1=[[@{d20}+@{constitution_save_bonus}@{pbd_safe}]]}} @{rtype}+@{constitution_save_bonus}@{pbd_safe}]]}} @{global_save_mod} @{charname_output}" data-i18n="constitution">Constitution</button>
                    </div>
                    <div class="saving-throw">
                        <input type="checkbox" name="attr_intelligence_save_prof" title="@{intelligence_save_prof}" value="(@{pb})">
                        <span name="attr_intelligence_save_bonus" title="@{intelligence_save_bonus}">0</span>
                        <button type="roll" name="roll_intelligence_save" value="@{wtype}&{template:simple} {{rname=^{intelligence-save-u}}} {{mod=@{intelligence_save_bonus}}} {{r1=[[@{d20}+@{intelligence_save_bonus}@{pbd_safe}]]}} @{rtype}+@{intelligence_save_bonus}@{pbd_safe}]]}} @{global_save_mod} @{charname_output}" data-i18n="intelligence">Intelligence</button>
                    </div>
                    <div class="saving-throw">
                        <input type="checkbox" name="attr_wisdom_save_prof" title="@{wisdom_save_prof}" value="(@{pb})">
                        <span name="attr_wisdom_save_bonus" title="@{wisdom_save_bonus}">0</span>
                        <button type="roll" name="roll_wisdom_save" value="@{wtype}&{template:simple} {{rname=^{wisdom-save-u}}} {{mod=@{wisdom_save_bonus}}} {{r1=[[@{d20}+@{wisdom_save_bonus}@{pbd_safe}]]}} @{rtype}+@{wisdom_save_bonus}@{pbd_safe}]]}} @{global_save_mod} @{charname_output}" data-i18n="wisdom">Wisdom</button>
                    </div>
                    <div class="saving-throw">
                        <input type="checkbox" name="attr_charisma_save_prof" title="@{charisma_save_prof}" value="(@{pb})">
                        <span name="attr_charisma_save_bonus" title="@{charisma_save_bonus}">0</span>
                        <button type="roll" name="roll_charisma_save" value="@{wtype}&{template:simple} {{rname=^{charisma-save-u}}} {{mod=@{charisma_save_bonus}}} {{r1=[[@{d20}+@{charisma_save_bonus}@{pbd_safe}]]}} @{rtype}+@{charisma_save_bonus}@{pbd_safe}]]}} @{global_save_mod} @{charname_output}" data-i18n="charisma">Charisma</button>
                    </div>
                    <input type="hidden" class="toggleflag" name="attr_global_save_mod_flag">
                    <div class="hidden globalattack">
                        <input type="checkbox" name="attr_global_save_mod" value="{{global=[[@{global_save_mod_field}]]}}">
                        <textarea type="textarea" name="attr_global_save_mod_field" placeholder="1d4[BLESS]" style="width: 125px;"></textarea>
                        <span class="label" data-i18n="global-save-u">GLOBAL SAVE MODIFIER</span>
                    </div>
                    <div class="label">
                        <span data-i18n="saving-throws-u">SAVING THROWS</span>
                    </div>
                </div>
                <div class="skills-container skills-list">
                    <div data-i18n-list="skills-list">
                        <div class="skill" data-i18n-list-item="acrobatics">
                            <input type="checkbox" name="attr_acrobatics_prof" title="@{acrobatics_prof}" value="(@{pb}*@{acrobatics_type})">
                            <span name="attr_acrobatics_bonus" title="@{acrobatics_bonus}">0</span>
                            <button type="roll" name="roll_acrobatics" value="@{wtype}&{template:simple} {{rname=^{acrobatics-u}}} {{mod=@{acrobatics_bonus}}} {{r1=[[@{d20}+@{acrobatics_bonus}@{pbd_safe}]]}} @{rtype}+@{acrobatics_bonus}@{pbd_safe}]]}} @{global_skill_mod} @{charname_output}" data-i18n="acrobatics-core">Acrobatics <span>(Dex)</span></button>
                        </div>
                        <div class="skill" data-i18n-list-item="animal_handling">
                            <input type="checkbox" name="attr_animal_handling_prof" title="@{animal_handling_prof}" value="(@{pb}*@{animal_handling_type})">
                            <span name='attr_animal_handling_bonus' title='@{animal_handling_bonus}'>0</span>
                            <button type='roll' name='roll_animal_handling' value='@{wtype}&{template:simple} {{rname=^{animal_handling-u}}} {{mod=@{animal_handling_bonus}}} {{r1=[[@{d20}+@{animal_handling_bonus}@{pbd_safe}]]}} @{rtype}+@{animal_handling_bonus}@{pbd_safe}]]}} @{global_skill_mod} @{charname_output}' data-i18n='animal_handling-core'>Animal Handling <span>(Wis)</span></button>
                        </div>
                        <div class="skill" data-i18n-list-item="arcana">
                            <input type="checkbox" name="attr_arcana_prof" title="@{arcana_prof}" value="(@{pb}*@{arcana_type})">
                            <span name='attr_arcana_bonus' title='@{arcana_bonus}'>0</span>
                            <button type='roll' name='roll_arcana' value='@{wtype}&{template:simple} {{rname=^{arcana-u}}} {{mod=@{arcana_bonus}}} {{r1=[[@{d20}+@{arcana_bonus}@{pbd_safe}]]}} @{rtype}+@{arcana_bonus}@{pbd_safe}]]}} @{global_skill_mod} @{charname_output}' data-i18n='arcana-core'>Arcana <span>(Int)</span></button>
                        </div>
                        <div class="skill" data-i18n-list-item="athletics">
                            <input type="checkbox" name="attr_athletics_prof" title="@{athletics_prof}" value="(@{pb}*@{athletics_type})">
                            <span name='attr_athletics_bonus' title='@{athletics_bonus}'>0</span>
                            <button type='roll' name='roll_athletics' value='@{wtype}&{template:simple} {{rname=^{athletics-u}}} {{mod=@{athletics_bonus}}} {{r1=[[@{d20}+@{athletics_bonus}@{pbd_safe}]]}} @{rtype}+@{athletics_bonus}@{pbd_safe}]]}} @{global_skill_mod} @{charname_output}' data-i18n='athletics-core'>Athletics <span>(Str)</span></button>
                        </div>
                        <div class="skill" data-i18n-list-item="deception">
                            <input type="checkbox" name="attr_deception_prof" title="@{deception_prof}" value="(@{pb}*@{deception_type})">
                            <span name='attr_deception_bonus' title='@{deception_bonus}'>0</span>
                            <button type='roll' name='roll_deception' value='@{wtype}&{template:simple} {{rname=^{deception-u}}} {{mod=@{deception_bonus}}} {{r1=[[@{d20}+@{deception_bonus}@{pbd_safe}]]}} @{rtype}+@{deception_bonus}@{pbd_safe}]]}} @{global_skill_mod} @{charname_output}' data-i18n='deception-core'>Deception <span>(Cha)</span></button>
                        </div>
                        <div class="skill" data-i18n-list-item="history">
                            <input type="checkbox" name="attr_history_prof" title="@{history_prof}" value="(@{pb}*@{history_type})">
                            <span name='attr_history_bonus' title='@{history_bonus}'>0</span>
                            <button type='roll' name='roll_history' value='@{wtype}&{template:simple} {{rname=^{history-u}}} {{mod=@{history_bonus}}} {{r1=[[@{d20}+@{history_bonus}@{pbd_safe}]]}} @{rtype}+@{history_bonus}@{pbd_safe}]]}} @{global_skill_mod} @{charname_output}' data-i18n='history-core'>History <span>(Int)</span></button>
                        </div>
                        <div class="skill" data-i18n-list-item="insight">
                            <input type="checkbox" name="attr_insight_prof" title="@{insight_prof}" value="(@{pb}*@{insight_type})">
                            <span name='attr_insight_bonus' title='@{insight_bonus}'>0</span>
                            <button type='roll' name='roll_insight' value='@{wtype}&{template:simple} {{rname=^{insight-u}}} {{mod=@{insight_bonus}}} {{r1=[[@{d20}+@{insight_bonus}@{pbd_safe}]]}} @{rtype}+@{insight_bonus}@{pbd_safe}]]}} @{global_skill_mod} @{charname_output}' data-i18n='insight-core'>Insight <span>(Wis)</span></button>
                        </div>
                        <div class="skill" data-i18n-list-item="intimidation">
                            <input type="checkbox" name="attr_intimidation_prof" title="@{intimidation_prof}" value="(@{pb}*@{intimidation_type})">
                            <span name='attr_intimidation_bonus' title='@{intimidation_bonus}'>0</span>
                            <button type='roll' name='roll_intimidation' value='@{wtype}&{template:simple} {{rname=^{intimidation-u}}} {{mod=@{intimidation_bonus}}} {{r1=[[@{d20}+@{intimidation_bonus}@{pbd_safe}]]}} @{rtype}+@{intimidation_bonus}@{pbd_safe}]]}} @{global_skill_mod} @{charname_output}' data-i18n='intimidation-core'>Intimidation <span>(Cha)</span></button>
                        </div>
                        <div class="skill" data-i18n-list-item="investigation">
                            <input type="checkbox" name="attr_investigation_prof" title="@{investigation_prof}" value="(@{pb}*@{investigation_type})">
                            <span name='attr_investigation_bonus' title='@{investigation_bonus}'>0</span>
                            <button type='roll' name='roll_investigation' value='@{wtype}&{template:simple} {{rname=^{investigation-u}}} {{mod=@{investigation_bonus}}} {{r1=[[@{d20}+@{investigation_bonus}@{pbd_safe}]]}} @{rtype}+@{investigation_bonus}@{pbd_safe}]]}} @{global_skill_mod} @{charname_output}' data-i18n='investigation-core'>Investigation <span>(Int)</span></button>
                        </div>
                        <div class="skill" data-i18n-list-item="medicine">
                            <input type="checkbox" name="attr_medicine_prof" title="@{medicine_prof}" value="(@{pb}*@{medicine_type})">
                            <span name='attr_medicine_bonus' title='@{medicine_bonus}'>0</span>
                            <button type='roll' name='roll_medicine' value='@{wtype}&{template:simple} {{rname=^{medicine-u}}} {{mod=@{medicine_bonus}}} {{r1=[[@{d20}+@{medicine_bonus}@{pbd_safe}]]}} @{rtype}+@{medicine_bonus}@{pbd_safe}]]}} @{global_skill_mod} @{charname_output}' data-i18n='medicine-core'>Medicine <span>(Wis)</span></button>
                        </div>
                        <div class="skill" data-i18n-list-item="nature">
                            <input type="checkbox" name="attr_nature_prof" title="@{nature_prof}" value="(@{pb}*@{nature_type})">
                            <span name='attr_nature_bonus' title='@{nature_bonus}'>0</span>
                            <button type='roll' name='roll_nature' value='@{wtype}&{template:simple} {{rname=^{nature-u}}} {{mod=@{nature_bonus}}} {{r1=[[@{d20}+@{nature_bonus}@{pbd_safe}]]}} @{rtype}+@{nature_bonus}@{pbd_safe}]]}} @{global_skill_mod} @{charname_output}' data-i18n='nature-core'>Nature <span>(Int)</span></button>
                        </div>
                        <div class="skill" data-i18n-list-item="perception">
                            <input type="checkbox" name="attr_perception_prof" title="@{perception_prof}" value="(@{pb}*@{perception_type})">
                            <span name='attr_perception_bonus' title='@{perception_bonus}'>0</span>
                            <button type='roll' name='roll_perception' value='@{wtype}&{template:simple} {{rname=^{perception-u}}} {{mod=@{perception_bonus}}} {{r1=[[@{d20}+@{perception_bonus}@{pbd_safe}]]}} @{rtype}+@{perception_bonus}@{pbd_safe}]]}} @{global_skill_mod} @{charname_output}' data-i18n='perception-core'>Perception <span>(Wis)</span></button>
                        </div>
                        <div class="skill" data-i18n-list-item="performance">
                            <input type="checkbox" name="attr_performance_prof" title="@{performance_prof}" value="(@{pb}*@{performance_type})">
                            <span name='attr_performance_bonus' title='@{performance_bonus}'>0</span>
                            <button type='roll' name='roll_performance' value='@{wtype}&{template:simple} {{rname=^{performance-u}}} {{mod=@{performance_bonus}}} {{r1=[[@{d20}+@{performance_bonus}@{pbd_safe}]]}} @{rtype}+@{performance_bonus}@{pbd_safe}]]}} @{global_skill_mod} @{charname_output}' data-i18n='performance-core'>Performance <span>(Cha)</span></button>
                        </div>
                        <div class="skill" data-i18n-list-item="persuasion">
                            <input type="checkbox" name="attr_persuasion_prof" title="@{persuasion_prof}" value="(@{pb}*@{persuasion_type})">
                            <span name='attr_persuasion_bonus' title='@{persuasion_bonus}'>0</span>
                            <button type='roll' name='roll_persuasion' value='@{wtype}&{template:simple} {{rname=^{persuasion-u}}} {{mod=@{persuasion_bonus}}} {{r1=[[@{d20}+@{persuasion_bonus}@{pbd_safe}]]}} @{rtype}+@{persuasion_bonus}@{pbd_safe}]]}} @{global_skill_mod} @{charname_output}' data-i18n='persuasion-core'>Persuasion <span>(Wis)</span></button>
                        </div>
                        <div class="skill" data-i18n-list-item="religion">
                            <input type="checkbox" name="attr_religion_prof" title="@{religion_prof}" value="(@{pb}*@{religion_type})">
                            <span name='attr_religion_bonus' title='@{religion_bonus}'>0</span>
                            <button type='roll' name='roll_religion' value='@{wtype}&{template:simple} {{rname=^{religion-u}}} {{mod=@{religion_bonus}}} {{r1=[[@{d20}+@{religion_bonus}@{pbd_safe}]]}} @{rtype}+@{religion_bonus}@{pbd_safe}]]}} @{global_skill_mod} @{charname_output}' data-i18n='religion-core'>Religion <span>(Int)</span></button>
                        </div>
                        <div class="skill" data-i18n-list-item="sleight_of_hand">
                            <input type="checkbox" name="attr_sleight_of_hand_prof" title="@{sleight_of_hand_prof}" value="(@{pb}*@{sleight_of_hand_type})">
                            <span name='attr_sleight_of_hand_bonus' title='@{sleight_of_hand_bonus}'>0</span>
                            <button type='roll' name='roll_sleight_of_hand' value='@{wtype}&{template:simple} {{rname=^{sleight_of_hand-u}}} {{mod=@{sleight_of_hand_bonus}}} {{r1=[[@{d20}+@{sleight_of_hand_bonus}@{pbd_safe}]]}} @{rtype}+@{sleight_of_hand_bonus}@{pbd_safe}]]}} @{global_skill_mod} @{charname_output}' data-i18n='sleight_of_hand-core'>Sleight of Hand <span>(Dex)</span></button>
                        </div>
                        <div class="skill" data-i18n-list-item="stealth">
                            <input type="checkbox" name="attr_stealth_prof" title="@{stealth_prof}" value="(@{pb}*@{stealth_type})">
                            <span name='attr_stealth_bonus' title='@{stealth_bonus}'>0</span>
                            <button type='roll' name='roll_stealth' value='@{wtype}&{template:simple} {{rname=^{stealth-u}}} {{mod=@{stealth_bonus}}} {{r1=[[@{d20}+@{stealth_bonus}@{pbd_safe}]]}} @{rtype}+@{stealth_bonus}@{pbd_safe}]]}} @{global_skill_mod} @{charname_output}' data-i18n='stealth-core'>Stealth <span>(Dex)</span></button>
                        </div>
                        <div class="skill" data-i18n-list-item="survival">
                            <input type="checkbox" name="attr_survival_prof" title="@{survival_prof}" value="(@{pb}*@{survival_type})">
                            <span name='attr_survival_bonus' title='@{survival_bonus}'>0</span>
                            <button type='roll' name='roll_survival' value='@{wtype}&{template:simple} {{rname=^{survival-u}}} {{mod=@{survival_bonus}}} {{r1=[[@{d20}+@{survival_bonus}@{pbd_safe}]]}} @{rtype}+@{survival_bonus}@{pbd_safe}]]}} @{global_skill_mod} @{charname_output}' data-i18n='survival-core'>Survival <span>(Wis)</span></button>
                        </div>
                    </div>
                    <div class="label">
                        <span data-i18n="skills-u">SKILLS</span>
                    </div>
                </div>
            </div>
            <div class="insp-prof-container" style="width: 100%; margin-top: 2px;">
                <div class="value">
                    <!-- <input type="text" name="attr_passive_wisdom" title="@{passive_wisdom}" value="(10+@{perception_bonus}+@{passiveperceptionmod})" disabled="true" ><span></span> -->
                    <span name="attr_passive_wisdom"></span>
                </div>
                <div class="label" style="width: 217px;">
                    <span data-i18n="pass-wis-u">PASSIVE WISDOM (PERCEPTION)</span>
                </div>
            </div>
            <div class="tool_proficiencies" style="margin-bottom: 10px; min-height: 100px; position: relative;">
                <div class="top">
                    <span class="label" style="width: 106px;" data-i18n="tool-u">TOOL</span>
                    <span class="label" style="width: 35px;" data-i18n="pro-u">PRO</span>
                    <span class="label" style="width: 50px;" data-i18n="attr-u">ATTRIBUTE</span>
                </div>
                 <fieldset class="repeating_tool">
                    <div class="tool">
                        <input class="options-flag" type="checkbox" name="attr_options-flag" checked="checked"><span>y</span>
                        <div class="options">
                            <div class="row">
                                <span data-i18n="name:-u">NAME:</span>
                                <input type="text" name="attr_toolname" style="width: 120px;">
                            </div>
                            <div class="row">
                                <span data-i18n="prof-bonus:-u">PROFICIENCY BONUS:</span>
                                <select name="attr_toolbonus_base">
                                    <option value="(@{pb})" selected="selected" data-i18n="prof-u">PROFICIENT</option>
                                    <option value="(@{pb}*2)" data-i18n="expertise-u">EXPERTISE</option>
                                    <option value="(floor(@{pb}/2))" data-i18n="jack-of-all-u">JACK OF ALL TRADES</option>
                                </select>
                            </div>
                            <div class="row">
                                <span data-i18n="attr:-u">ATTRIBUTE:</span>
                                <select name="attr_toolattr_base">
                                    <option value="@{strength_mod}" selected="selected" data-i18n="strength-u">STRENGTH</option>
                                    <option value="@{dexterity_mod}" data-i18n="dexterity-u">DEXTERITY</option>
                                    <option value="@{constitution_mod}" data-i18n="constitution-u">CONSTITUTION</option>
                                    <option value="@{intelligence_mod}" data-i18n="intelligence-u">INTELLIGENCE</option>
                                    <option value="@{wisdom_mod}" data-i18n="wisdom-u">WISDOM</option>
                                    <option value="@{charisma_mod}" data-i18n="charisma-u">CHARISMA</option>
                                    <option value="?{Attribute?|Strength,@{strength_mod}|Dexterity,@{dexterity_mod}|Constitution,@{constitution_mod}|Intelligence,@{intelligence_mod}|Wisdom,@{wisdom_mod}|Charisma,@{charisma_mod}}" data-i18n="query-attr-u">QUERY ATTRIBUTE</option>
                                </select>
                                <span data-i18n="mods:-u">MODS:</span>
                                <input type="text" class="num" name="attr_tool_mod" title="@{tool_mod}" value="0">
                            </div>
                        </div>
                        <div class="display">
                            <button type="roll" name="roll_tool" value="@{wtype}&{template:simple} {{rname=@{toolname}}} {{mod=@{toolbonus}}} {{r1=[[@{d20}+@{toolbonus}@{pbd_safe}]]}} @{rtype}+@{toolbonus}@{pbd_safe}]]}} @{global_skill_mod} @{charname_output}">
                                <span name="attr_toolname" style="width: 100px;"></span>
                                <input type="text" name="attr_toolbonus" style="width: 40px; text-align: center;">
                                <input type="text" name="attr_toolattr" style="width: 80px;">
                            </button>
                        </div>
                    </div>
                </fieldset>
                <input type="hidden" class="toggleflag" name="attr_global_skill_mod_flag">
                <div class="hidden globalattack">
                    <input type="checkbox" name="attr_global_skill_mod" value="{{global=[[@{global_skill_mod_field}]]}}">
                    <textarea type="textarea" name="attr_global_skill_mod_field" placeholder="1d4[GUIDANCE]"></textarea>
                    <span class="label" data-i18n="global-skill-u">GLOBAL SKILL MODIFIER</span>
                </div>
                <div class="label" style="position: absolute; bottom: 0px; width: 100%; text-align: center;">
                    <span data-i18n="tool-prof-u" style="display: inline;">TOOL PROFICIENCIES</span><span style="display: inline;"> & </span><span data-i18n="custom-skills-u" style="display: inline;">CUSTOM SKILLS</span>
                </div>
            </div>
            <div class="textbox-container proficiencies"> 
                <input type="hidden" class="inventoryflag" name="attr_simpleproficencies" value="complex">
                <textarea class="sheet-simple" name="attr_other_proficiencies_and_languages" style="min-height: 91px; height: 91px;"></textarea>
                <div class="complex">
                    <div class="top">
                        <span class="label" style="width: 60px;" data-i18n="type-u">TYPE</span>
                        <span class="label" style="width: 135px;" data-i18n="proficency-u">PROFICIENCY</span>
                    </div>
                    <fieldset class="repeating_proficiencies">
                        <div class="proficiency">
                            <input class="options-flag" type="checkbox" name="attr_options-flag" checked="checked"><span>y</span>
                            <div class="options">
                                <div class="row">
                                    <span data-i18n="type:-u">TYPE:</span>
                                    <select name="attr_prof_type">
                                        <option selected="selected" data-i18n="lang-u">LANGUAGE</option>
                                        <option data-i18n="weapon-u">WEAPON</option>
                                        <option data-i18n="armor-u">ARMOR</option>
                                        <option data-i18n="other-u">OTHER</option>
                                    </select>
                                </div>
                                <div class="row" style="margin-bottom: 3px;">
                                    <span data-i18n="proficency-u">PROFICIENCY</span><span>:</span>
                                    <input type="text" name="attr_name" style="width: 165px;" placeholder="Elven, Dwarven, and Common">
                                </div>
                            </div>
                            <div class="display" style="margin-bottom: 2px;">
                                <button type="roll" name="roll_output" value="@{wtype}&{template:traits} @{charname_output} {{name=@{prof_type} PROFICIENCY}} {{description=@{name}}}">
                                    <span name="attr_prof_type" style="width: 55px;"></span>
                                    <span name="attr_name" style="width: 159px;"></span>
                                </button>
                            </div>
                        </div>
                    </fieldset>
                </div>
                <div class="label">
                    <span style="margin-top: -10px;" data-i18n="other-prof-langs-u">OTHER PROFICIENCIES & LANGUAGES</span>
                </div>
            </div>
        </div>
        <div class="col col2">
            <div class="ac-init-speed-container">
                <div class="ac">
                    <input type="text" name="attr_ac" title="@{ac}">
                    <span class="label pc-ac" data-i18n="armor-class-u">ARMOR CLASS</span>
                </div>
                <div class="init">
                    <span name="attr_initiative_bonus" title="@{initiative_bonus}"></span>
                    <button type="roll" name="roll_initiative" value="@{wtype}&{template:simple} {{rname=^{init-u}}} {{mod=@{initiative_bonus}}} {{r1=[[@{initiative_style}+@{initiative_bonus}@{pbd_safe}[INIT] &{tracker}]]}} {{normal=1}} @{charname_output}" data-i18n="init-u">INITIATIVE</button>
                </div>
                <div class="speed">
                    <input type="text" name="attr_speed" title="@{speed}">
                    <span class="label" data-i18n="speed-u">SPEED</span>
                </div>
            </div>
            <div class="hp">
                <div class="top">
                    <span data-i18n="hp-max-u">Hit Point Maximum</span>
                    <input type="text" name="attr_hp_max" title="@{hp_max}">
                </div>
                <input type="number" name="attr_hp" title="@{hp}">
                <span class="label" data-i18n="hp-current-u">CURRENT HIT POINTS</span>
            </div>
            <div class="hp" style="height: 56px;">
                <input type="number" name="attr_hp_temp" title="@{hp_temp}">
                <span class="label" data-i18n="hp-temp-u">TEMPORARY HIT POINTS</span>
            </div>
            <div class="hdice-dsaves-container" style="width: 242px;">
                <div class="subcontainer">
                    <div class="top">
                        <span data-i18n="total">Total</span>
                        <input type="text" name="attr_hit_dice_max" title="@{hit_dice_max}">
                    </div>
                    <input type="number" name="attr_hit_dice" title="@{hit_dice}" style="margin-bottom: -6px;">
                    <button type="roll" name="roll_hit_dice" value="@{wtype}&{template:simple} {{rname=^{hit-dice-u}}} {{mod=D@{hitdie_final}+[[@{constitution_mod}[CON]]]}} {{r1=[[1d@{hitdie_final}+[[@{constitution_mod}]][CON]]]}} {{normal=1}} @{charname_output}" data-i18n="hit-dice-u">HIT DICE</button>
                </div>
                <div class="subcontainer" style="float: right;">
                    <div class="row-container">
                        <span class="label" data-i18n="successes-u">SUCCESSES</span>
                        <input type="checkbox" name="attr_deathsave_succ1">
                        <input type="checkbox" name="attr_deathsave_succ2">
                        <input type="checkbox" name="attr_deathsave_succ3">
                    </div>
                    <div class="row-container">
                        <span class="label" data-i18n="failures-u">FAILURES</span>
                        <input type="checkbox" name="attr_deathsave_fail1">
                        <input type="checkbox" name="attr_deathsave_fail2">
                        <input type="checkbox" name="attr_deathsave_fail3">
                    </div>
                    <button type="roll" name="roll_death_save" style="margin-top: 6px;" value="@{wtype}&{template:simple} {{rname=^{death-save-u}}} {{mod=@{death_save_bonus}}} {{r1=[[@{d20}+@{death_save_bonus}[MOD]@{globalsavingthrowbonus}]]}} {{normal=1}} @{global_save_mod} @{charname_output}" data-i18n="death-saves-u">DEATH SAVES</button> 
                </div>
            </div>
            <input type="hidden" class="ammoflag" name="attr_ammotracking">
            <div class="attacks" style="position: relative;">
                <div class="top">
                    <span class="label" style="width: 95px;" data-i18n="name-u">NAME</span>
                    <span class="label" style="width: 35px;" data-i18n="atk-u">ATK</span>
                    <span class="label" style="width: 65px;" data-i18n="dmg-type-u">DAMAGE/TYPE</span>
                </div>
                <fieldset class="repeating_attack">
                    <div class="attack">
                        <input class="options-flag" type="checkbox" name="attr_options-flag" checked="checked"><span>y</span>
                        <div class="options">
                            <div class="row">
                                <span data-i18n="name:-u">NAME:</span>
                                <input type="text" name="attr_atkname">
                            </div>
                            <div class="row">
                                <input type="checkbox" name="attr_atkflag" value="{{attack=1}}" checked="checked">
                                <span data-i18n="attack:-u">ATTACK:</span>
                                <select name="attr_atkattr_base">
                                    <option value="@{strength_mod}" selected="selected" data-i18n="str-u">STR</option>
                                    <option value="@{dexterity_mod}" data-i18n="dex-u">DEX</option>
                                    <option value="@{constitution_mod}" data-i18n="con-u">CON</option>
                                    <option value="@{intelligence_mod}" data-i18n="int-u">INT</option>
                                    <option value="@{wisdom_mod}" data-i18n="wis-u">WIS</option>
                                    <option value="@{charisma_mod}" data-i18n="cha-u">CHA</option>
                                    <option value="0">-</option>
                                </select>
                                <span>+</span>
                                <input type="text" class="num" name="attr_atkmod" placeholder="0">
                                <span>+</span>
                                <input type="checkbox" name="attr_atkprofflag" value="(@{pb})" checked="checked" style="margin-left: 3px;">
                                <span data-i18n="proficient-u">PROFICIENT</span>
                            </div>
                            <div class="row">
                                <span style="margin-left: 17px;" data-i18n="range:-u">RANGE:</span>
                                <input type="text" name="attr_atkrange" placeholder="Self (60-foot cone)" style="width: 170px;" data-i18n-placeholder="range-place">
                            </div>
                            <div class="row">
                                <span style="margin-left: 17px;" data-i18n="magic-bonus:-u">MAGIC BONUS:</span>
                                <input type="text" class="num" name="attr_atkmagic" placeholder="0">
                                <span data-i18n="crit-range-u">CRIT RANGE:</span>
                                <input type="text" class="num" name="attr_atkcritrange" value="20" placeholder="20">
                            </div>
                            <div class="row">
                                <input type="checkbox" name="attr_dmgflag" value="{{damage=1}} {{dmg1flag=1}}" checked="checked">
                                <span data-i18n="damage:-u">DAMAGE:</span>
                                <input type="text" name="attr_dmgbase" placeholder="1d6" style="width: 50px;">
                                <span>+</span>
                                <select name="attr_dmgattr">
                                    <option value="@{strength_mod}" selected="selected" data-i18n="str-u">STR</option>
                                    <option value="@{dexterity_mod}" data-i18n="dex-u">DEX</option>
                                    <option value="@{constitution_mod}" data-i18n="con-u">CON</option>
                                    <option value="@{intelligence_mod}" data-i18n="int-u">INT</option>
                                    <option value="@{wisdom_mod}" data-i18n="wis-u">WIS</option>
                                    <option value="@{charisma_mod}" data-i18n="cha-u">CHA</option>
                                    <option value="0">-</option>
                                </select>
                                <span>+</span>
                                <input type="text" class="num" name="attr_dmgmod" placeholder="0">
                            </div>
                            <div class="row">
                                <span style="margin-left: 17px;" data-i18n="type:-u">TYPE:</span>
                                <input type="text" name="attr_dmgtype" placeholder="Slashing" style="width: 50px;" data-i18n-placeholder="dmg-type-place">
                                <span data-i18n="crit:-u">CRIT:</span>
                                <input type="text" name="attr_dmgcustcrit" placeholder="1d6" style="width: 80px;">
                            </div>
                            <div class="row">
                                <input type="checkbox" name="attr_dmg2flag" value="{{damage=1}} {{dmg2flag=1}}">
                                <span data-i18n="damage2:-u">DAMAGE2:</span>
                                <input type="text" name="attr_dmg2base" placeholder="1d6" style="width: 50px;">
                                <span>+</span>
                                <select name="attr_dmg2attr">
                                    <option value="@{strength_mod}" data-i18n="str-u">STR</option>
                                    <option value="@{dexterity_mod}" data-i18n="dex-u">DEX</option>
                                    <option value="@{constitution_mod}" data-i18n="con-u">CON</option>
                                    <option value="@{intelligence_mod}" data-i18n="int-u">INT</option>
                                    <option value="@{wisdom_mod}" data-i18n="wis-u">WIS</option>
                                    <option value="@{charisma_mod}" data-i18n="cha-u">CHA</option>
                                    <option value="0" selected="selected">-</option>
                                </select>
                                <span>+</span>
                                <input type="text" class="num" name="attr_dmg2mod" placeholder="0">
                            </div>
                            <div class="row">
                                <span style="margin-left: 17px;" data-i18n="type:-u">TYPE:</span>
                                <input type="text" name="attr_dmg2type" placeholder="Slashing" style="width: 50px;" data-i18n-placeholder="dmg-type-place">
                                <span data-i18n="crit:-u">CRIT:</span>
                                <input type="text" name="attr_dmg2custcrit" placeholder="1d6" style="width: 80px;">
                            </div>
                            <div class="row">
                                <input type="checkbox" name="attr_saveflag" value="{{save=1}} {{saveattr=@{saveattr}}} {{savedesc=@{saveeffect}}} {{savedc=[[[[@{savedc}]][SAVE]]]}}">
                                <span data-i18n="saving-throw:-u">SAVING THROW:</span>
                                <select name="attr_saveattr">
                                    <option value="Strength" selected="selected" data-i18n="str-u">STR</option>
                                    <option value="Dexterity" data-i18n="dex-u">DEX</option>
                                    <option value="Constitution" data-i18n="con-u">CON</option>
                                    <option value="Intelligence" data-i18n="int-u">INT</option>
                                    <option value="Wisdom" data-i18n="wis-u">WIS</option>
                                    <option value="Charisma" data-i18n="cha-u">CHA</option>
                                </select>
                                <span data-i18n="vs-dc:-u">VS DC:</span>
                                <select name="attr_savedc">
                                    <option value="(@{spell_save_dc})" selected="selected" data-i18n="spell-u">SPELL</option>
                                    <option value="(@{strength_mod}+8+@{pb})" data-i18n="str-u">STR</option>
                                    <option value="(@{dexterity_mod}+8+@{pb})" data-i18n="dex-u">DEX</option>
                                    <option value="(@{constitution_mod}+8+@{pb})" data-i18n="con-u">CON</option>
                                    <option value="(@{intelligence_mod}+8+@{pb})" data-i18n="int-u">INT</option>
                                    <option value="(@{wisdom_mod}+8+@{pb})" data-i18n="wis-u">WIS</option>
                                    <option value="(@{charisma_mod}+8+@{pb})" data-i18n="cha-u">CHA</option>
                                    <option value="(@{saveflat})" data-i18n="flat-u">FLAT</option>
                                </select>
                                <input class="flatflag" type="hidden" name="attr_savedc">
                                <input class="num flat" type="text" name="attr_saveflat" placeholder="10" value="10">
                            </div>
                            <div class="row">
                                <span data-i18n="save-effect:-u">SAVE EFFECT:</span>
                                <input type="text" name="attr_saveeffect" placeholder="half damage" style="width: 160px;" data-i18n-placeholder="save-effect-place">
                            </div>
                            <div class="row ammo">
                                <span data-i18n="ammunition:-u">AMMUNITION:</span>
                                <input type="text" name="attr_ammo" placeholder="Arrows" style="width: 160px;" data-i18n-placeholder="ammunition-place">
                            </div>
                            <div class="row">
                                <span data-i18n="description:-u">DESCRIPTION:</span>
                                <textarea name="attr_atk_desc" placeholder="Up to 2 creatures within 5 feet" data-i18n-placeholder="description-place"></textarea>
                            </div>
                        </div>
                        <div class="display">
                            <button type="roll" name="roll_attack" value="@{rollbase}">
                                <span name="attr_atkname" style="width: 85px;"></span>
                                <input type="text" name="attr_atkbonus" style="width: 40px; text-align: center;" value="">
                                <input type="text" name="attr_atkdmgtype" style="width: 90px;" value="">
                            </button>
                        </div>
                    </div>
                    <input type="hidden" name="attr_rollbase">
                    <input type="hidden" name="attr_rollbase_dmg">
                    <input type="hidden" name="attr_rollbase_crit">
                    <input type="hidden" name="attr_hldmg">
                    <input type="hidden" name="attr_spelllevel">
                    <input type="hidden" name="attr_itemid">
                    <input type="hidden" name="attr_spellid">
                    <input type="hidden" name="attr_spell_innate">
                    <button type="roll" name="roll_attack_dmg" style="display: none;" value="@{rollbase_dmg}"></button>
                    <button type="roll" name="roll_attack_crit" style="display: none;" value="@{rollbase_crit}"></button>
                </fieldset>
                <input type="hidden" class="toggleflag" name="attr_global_attack_mod_flag">
                <div class="hidden globalattack">
                    <input type="checkbox" name="attr_global_attack_mod" value="{{globalattack=[[@{global_attack_mod_field}]]}}">
                    <textarea type="textarea" name="attr_global_attack_mod_field" placeholder="1d4[BLESS]"></textarea>
                    <span class="label" data-i18n="global-attack-u">GLOBAL ATTACK MODIFIER</span>
                </div>
                <input type="hidden" class="toggleflag" name="attr_global_damage_mod_flag">
                <div class="hidden globalattack">
                    <input type="checkbox" name="attr_global_damage_mod" value="{{globaldamage=[[@{global_damage_mod_field}]]}}">
                    <input type="hidden" name="attr_global_damage_mod_crit" value="0">
                    <textarea type="textarea" name="attr_global_damage_mod_field" placeholder="1d6[SNEAK ATTACK]"></textarea>
                    <span class="label" data-i18n="global-damage-u">GLOBAL DAMAGE MODIFIER</span>
                    <div class="row" style="margin-top: -8px; margin-bottom: 10px;">
                        <span style="display: inline; margin-left: 25px;" data-i18n="type:-u">TYPE:</span>
                        <input type="text" name="attr_global_damage_type" value="">
                    </div>
                </div>
                <span class="label" style="margin-top: 0px; position: absolute; bottom: 0px;" data-i18n="atk-spellcasting-u">ATTACKS & SPELLCASTING</span>
            </div>
            <div class="equipment">
                <div class="money">
                    <div class="coin">
                        <span class="label" data-i18n="copper-piece-u">CP</span>
                        <input type="text" name="attr_cp" title="@{cp}">
                    </div>
                    <div class="coin">
                        <span class="label" data-i18n="silver-piece-u">SP</span>
                        <input type="text" name="attr_sp" title="@{sp}">
                    </div>
                    <div class="coin">
                        <span class="label" data-i18n="electrum-piece-u">EP</span>
                        <input type="text" name="attr_ep" title="@{ep}">
                    </div>
                    <div class="coin">
                        <span class="label" data-i18n="gold-piece-u">GP</span>
                        <input type="text" name="attr_gp" title="@{gp}">
                    </div>
                    <div class="coin">
                        <span class="label" data-i18n="platinum-piece-u">PP</span>
                        <input type="text" name="attr_pp" title="@{pp}">
                    </div>
                </div>
                <input type="hidden" class="inventoryflag" name="attr_simpleinventory" value="complex">
                <textarea class="simple" name="attr_equipment"></textarea>
                <div class="complex">
                    <input type="hidden" class="warningflag" name="attr_armorwarningflag">
                    <div class="warning">
                        <span data-i18n="warning-armor-sets-u">
                            <input type="checkbox" name="attr_armorwarning" value="hide">
                            WARNING - MULTIPLE SETS OF ARMOR OR SHIELDS HAVE BEEN ADDED AND AC IS NOT CORRECTLY CALCULATED. UNEQUIP THE ARMOR PIECE FROM THE ITEM DETAILS.
                        </span>
                    </div>
                    <div class="header" style="height: auto;">
                        <span class="pictos" style="width: 25px; font-size: 15px;">*</span>
                        <span style="width: 100px; text-align: left;" data-i18n="item-name-u">ITEM NAME</SPAN>
                        <span style="width: 25px;"><img src="https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/5th%20Edition%20OGL%20by%20Roll20/images/weight_lbs.png" style="width: 15px; margin-bottom: -3px;"></span>
                    </div>
                    <fieldset class="repeating_inventory">
                        <input type="hidden" class="equippedflag" name="attr_equipped">
                        <div class="item">
                            <input class="weight" type="text" name="attr_itemcount" value="1">
                            <input class="name" type="text" name="attr_itemname">
                            <input class="weight" type="text" name="attr_itemweight">
                            <input class="inventorysubflag" type="checkbox" name="attr_inventorysubflag"><span>i</span>
                            <div class="subitem">
                                <input class="equipped" type="checkbox" name="attr_equipped" value="1" checked="checked">
                                <span class="equippedlabel" data-i18n="equipped-u">EQUIPPED</span>
                                <input class="equipped" type="checkbox" name="attr_useasresource" value="1">
                                <span class="equippedlabel" data-i18n="use-as-resource-u">USE AS A RESOURCE</span>
                                <input class="equipped" type="checkbox" name="attr_hasattack" value="1">
                                <span class="equippedlabel" data-i18n="has-attack-u">HAS AN ATTACK</span>
                                <span class="label" data-i18n="prop:-u">PROP:</span>
                                <input class="subfield" type="text" name="attr_itemproperties">
                                <span class="label" data-i18n="mods:-u">MODS:</span>
                                <input class="subfield" type="text" name="attr_itemmodifiers">
                                <textarea class="subtextarea" name="attr_itemcontent"></textarea>
                            </div>
                            <input type="hidden" name="attr_itemattackid">
                            <input type="hidden" name="attr_itemresourceid">
                        </div>
                    </fieldset>
                    <div class="weighttotal">
                        <span class="label" data-i18n="total-weight-u">TOTAL WEIGHT</span>
                        <input type="text" name="attr_weighttotal" value="0">
                        <input type="hidden" class="encumberance" name="attr_encumberance">
                        <span class="encumb immobile" data-i18n="immobile-u">IMMOBILE</span>
                        <span class="encumb heavily" data-i18n="heavily-encumbered-u">HEAVILY ENCUMBERED</span>
                        <span class="encumb encumbered" data-i18n="encumbered-u">ENCUMBERED</span>
                        <span class="encumb over" data-i18n="over-carrying-cap-u">OVER CARRYING CAPACITY</span>
                    </div>
                </div>
                <span class="label" style="margin-top: 0px; position: absolute; bottom: 0px;" data-i18n="equipment-u">EQUIPMENT</span>
            </div>
        </div>
        <div class="col col3">
            <div class="textbox pibf">
                <input class="options-flag" type="checkbox" name="attr_options-flag-personality" checked="checked"><span>y</span>
                <div class="options">
                    <textarea name="attr_personality_traits" style="min-height: 50px; height: 50px;"></textarea>
                </div>
                <div class="display">
                    <span name="attr_personality_traits"></span>
                </div>
                <span class="label" data-i18n="personality-traits-u">PERSONALITY TRAITS</span>
            </div>
            <div class="textbox pibf">
                <input class="options-flag" type="checkbox" name="attr_options-flag-ideals" checked="checked"><span>y</span>
                <div class="options">
                    <textarea name="attr_ideals"></textarea>
                </div>
                <div class="display">
                    <span name="attr_ideals"></span>
                </div>
                <span class="label" data-i18n="ideals-u">IDEALS</span>
            </div>
            <div class="textbox pibf">
                <input class="options-flag" type="checkbox" name="attr_options-flag-bonds" checked="checked"><span>y</span>
                <div class="options">
                    <textarea name="attr_bonds"></textarea>
                </div>
                <div class="display">
                    <span name="attr_bonds"></span>
                </div>
                <span class="label" data-i18n="bonds-u">BONDS</span>
            </div>
            <div class="textbox pibf">
                <input class="options-flag" type="checkbox" name="attr_options-flag-flaws" checked="checked"><span>y</span>
                <div class="options">
                    <textarea name="attr_flaws" style="min-height: 46px; height: 46px;"></textarea>
                </div>
                <div class="display">
                    <span name="attr_flaws"></span>
                </div>
                <span class="label" data-i18n="flaws-u">FLAWS</span>
            </div>
            <div class="resources">
                <div class="hdice-dsaves-container" style="width: 246px; margin-top: 10px;">
                    <div class="subcontainer" style="height: 64px; width: 119px;">
                        <div class="top">
                            <span data-i18n="total">Total</span>
                            <input type="text" name="attr_class_resource_max" title="@{class_resource_max}">
                        </div>
                        <input type="number" name="attr_class_resource" title="@{class_resource}" style="margin-bottom: -6px;">
                        <input type="text" class="label" name="attr_class_resource_name" title="@{class_resource_name}" placeholder="CLASS RESOURCE" data-i18n-placeholder="class-resource-u">
                    </div>
                    <div class="subcontainer" style="height: 64px; width: 119px; float: right;">
                        <div class="top">
                            <span  data-i18n="total">Total</span>
                            <input type="text" name="attr_other_resource_max" title="@{other_resource_max}">
                        </div>
                        <input type="number" name="attr_other_resource" title="@{other_resource}" style="margin-bottom: -6px;">
                        <input type="text" class="label" name="attr_other_resource_name" title="@{other_resource_name}" placeholder="OTHER RESOURCE" data-i18n-placeholder="other-resource-u">
                        <input type="hidden" name="attr_other_resource_itemid">
                    </div>
                </div>
                <fieldset class="repeating_resource">
                    <div class="hdice-dsaves-container" style="width: 246px; margin-top: 10px;">
                        <div class="subcontainer" style="height: 64px; width: 119px;">
                            <div class="top">
                                <span data-i18n="total">Total</span>
                                <input type="text" name="attr_resource_left_max" title="@{repeating_resource_left_max}">
                            </div>
                            <input type="number" name="attr_resource_left" title="@{repeating_resource_left}" style="margin-bottom: -6px;">
                            <input type="text" class="label" name="attr_resource_left_name" title="@{repeating_resource_left_name}" placeholder="OTHER RESOURCE" data-i18n-placeholder="other-resource-u">
                            <input type="hidden" name="attr_resource_left_itemid">
                        </div>
                        <div class="subcontainer" style="height: 64px; width: 119px;">
                            <div class="top">
                                <span data-i18n="total">Total</span>
                                <input type="text" name="attr_resource_right_max" title="@{repeating_resource_right_max}">
                            </div>
                            <input type="number" name="attr_resource_right" title="@{repeating_resource_right}" style="margin-bottom: -6px;">
                            <input type="text" class="label" name="attr_resource_right_name" title="@{repeating_resource_right_name}" placeholder="OTHER RESOURCE" data-i18n-placeholder="other-resource-u">
                            <input type="hidden" name="attr_resource_right_itemid">
                        </div>
                    </div>
                </fieldset>
            </div>
            <div class="textbox traits" style="min-height: 480px;">
                <input type="hidden" class="inventoryflag" name="attr_simpletraits" value="complex">
                <textarea class="sheet-simple" name="attr_features_and_traits" style="min-height: 461px; height: 461px;"></textarea>
                <div class="complex">
                    <fieldset class="repeating_traits">
                        <div class="trait">
                            <button type="roll" name="roll_output" class="output" value="@{wtype}&{template:traits} @{charname_output} {{name=@{name}}} {{source=@{source}: @{source_type}}} {{description=@{description}}}">w</button> 
                            <input class="options-flag" type="checkbox" name="attr_options-flag" checked="checked"><span>y</span>
                            <input class="display-flag" type="checkbox" name="attr_display_flag">
                            <div class="options">
                                <div class="row">
                                    <span data-i18n="name:-u">NAME:</span>
                                    <input type="text" name="attr_name" style="width: 120px;">
                                </div>
                                <div class="row">
                                    <span data-i18n="source:-u">SOURCE:</span>
                                    <select name="attr_source">
                                        <option selected="selected" data-i18n="racial">Racial</option>
                                        <option data-i18n="class">Class</option>
                                        <option data-i18n="feat">Feat</option>
                                        <option data-i18n="background">Background</option>
                                        <option data-i18n="other">Other</option>
                                    </select>
                                </div>
                                <div class="row">
                                    <span data-i18n="source-type:-u">SOURCE TYPE:</span>
                                    <input type="text" name="attr_source_type" style="width: 160px;" placeholder="Dwarf/Fighter/4th Level">
                                </div>
                                <div class="row">
                                    <textarea name="attr_description" style="min-height: 200px; height: 200px;"></textarea>
                                </div>
                            </div>
                            <div class="display" style="margin-bottom: 2px;">
                                <span class="title" name="attr_name"></span>
                                <span class="subheader">
                                    <span name="attr_source"></span><span>: </span><span name="attr_source_type"></span>
                                </span>
                                <span class="desc" name="attr_description"></span>
                            </div>
                        </div>
                    </fieldset>
                </div>
                <span class="label" data-i18n="feats-traits-u" style="margin-top: 0px; position: absolute; bottom: 0px;">FEATURES & TRAITS</span>
            </div>
            <input type="hidden" class="missing-info-flag" name="attr_missing_info">
            <div class="missing-info">
                <span><span class="info-popup pictos">i</span> Looking for missing data?</span>
                <span class="missing-info-desc">Your data is in the simple version that can be re-enabled from the Settings(gear) tab of the character sheet. Under GENERAL OPTIONS and then FEATS & TRAITS. Set the section to be 'Simple'.</span>
            </div>
        </div>
        
    </div>
</div>
    
<div class="page bio">
    <div class="header">
        <div class="name-container">
            <img src="https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/5th%20Edition%20OGL%20by%20Roll20/images/srd5_360.png" style="padding-bottom: 5px;">
            <input type="text" name="attr_character_name" style="width: 100%;">
            <span class="label" data-i18n="char-name-u">CHARACTER NAME</span>
        </div>
        <div class="header-info">
            <div class="top" style="position: relative; top: 10px;">
                <div class="hlabel-container">
                    <input type="text" name="attr_age" style="width: 120px;">
                    <span class="label" data-i18n="age-u">AGE</span>
                </div>
                <div class="hlabel-container">
                    <input type="text" name="attr_size" style="width: 120px;">
                    <span class="label" data-i18n="size-u">SIZE</span>
                </div>
                <div class="hlabel-container">
                    <input type="text" name="attr_height" style="width: 120px;">
                    <span class="label" data-i18n="height-u">HEIGHT</span>
                </div>
                <div class="hlabel-container">
                    <input type="text" name="attr_weight" style="width: 120px;">
                    <span class="label" data-i18n="weight-u">WEIGHT</span>
                </div>
            </div>
            <div class="bottom">
                <div class="hlabel-container">
                    <input type="text" name="attr_eyes" style="width: 160px;">
                    <span class="label" data-i18n="eye-u">EYES</span>
                </div>
                <div class="hlabel-container">
                    <input type="text" name="attr_skin" style="width: 160px;">
                    <span class="label" data-i18n="skin-u">SKIN</span>
                </div>
                <div class="hlabel-container">
                    <input type="text" name="attr_hair" style="width: 160px;">
                    <span class="label" data-i18n="hair-u">HAIR</span>
                </div>
            </div>
        </div>
    </div>
    <div class="body">
        <div class="col col1">
            <div class="textbox">
                <textarea name="attr_character_appearance" style="min-height: 300px; height: 300px;"></textarea>
                <span class="label" data-i18n="char-appearance-u">CHARACTER APPEARANCE</span>
            </div>
            <div class="textbox">
                <textarea name="attr_character_backstory" style="min-height: 623px; height: 623px;"></textarea>
                <span class="label" data-i18n="char-backstory-u">CHARACTER BACKSTORY</span>
            </div>
        </div>
        <div class="col2-3">
            <div class="textbox">
                <textarea name="attr_allies_and_organizations" style="min-height: 288px; height: 300px;"></textarea>
                <span class="label" data-i18n="allies-orgs-u">ALLIES & ORGANIZATIONS</span>
            </div>
            <div class="textbox">
                <textarea name="attr_additional_feature_and_traits" style="min-height: 289px; height: 300px;"></textarea>
                <span class="label" data-i18n="add-feats-traits-u">ADDITIONAL FEATURES & TRAITS</span>
            </div>
            <div class="textbox">
                <textarea name="attr_treasure" style="min-height: 300px; height: 300px;"></textarea>
                <span class="label" data-i18n="treasure-u">TREASURE</span>
            </div>
        </div>
    </div>
</div>

<div class="page spells">
    <div class="header">
        <div class="name-container">
            <img src="https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/5th%20Edition%20OGL%20by%20Roll20/images/srd5_360.png" style="padding-bottom: 5px;">
            <input type="text" name="attr_character_name" style="width: 100%;">
            <span class="label" data-i18n="char-name-u">CHARACTER NAME</span>
        </div>
        <div class="header-info">
            <div class="part">
                <select name="attr_spellcasting_ability">
                    <option value="0*" data-i18n="none-u">NONE</option>
                    <option value="@{strength_mod}+" data-i18n="strength-u">STRENGTH</option>
                    <option value="@{dexterity_mod}+" data-i18n="dexterity-u">DEXTERITY</option>
                    <option value="@{constitution_mod}+" data-i18n="constitution-u">CONSTITUTION</option>
                    <option value="@{intelligence_mod}+" data-i18n="intelligence-u">INTELLIGENCE</option>
                    <option value="@{wisdom_mod}+" data-i18n="wisdom-u">WISDOM</option>
                    <option value="@{charisma_mod}+" data-i18n="charisma-u">CHARISMA</option>
                </select>
                <span class="label" data-i18n="spell-ability-u">SPELLCASTING ABILITY</span>
            </div>
            <div class="part">
                <span class="display" name="attr_spell_save_dc"></span>
                <span class="label" data-i18n="spell-save-dc-u">SPELL SAVE DC</span>
            </div>
            <div class="part">
                <span class="display" name="attr_spell_attack_bonus"></span>
                <span class="label" data-i18n="spell-atk-bonus-u">SPELL ATTACK BONUS</span>
            </div>
        </div>
    </div>
    <input type="hidden" class="spellicon_flag" name="attr_spellicon_flag" value="all">
    <div class="body">
        <div class="col col1">
            <div class="spell-level">
                <div class="level">
                    <span class="label">0</span>
                </div>
                <div class="cantrips">
                    <span class="label" data-i18n="cantrips-u">CANTRIPS</span>
                </div>
            </div>
            <div class="spell-container">
                <fieldset class="repeating_spell-cantrip">
                    <div class="spell">
                        <input class="options-flag" type="checkbox" name="attr_options-flag" checked="checked"><span>y</span>
                        <div class="options">
                            <div class="row">
                                <span data-i18n="name:-u">NAME:</span>
                                <input type="text" name="attr_spellname">
                            </div>
                            <div class="row">
                                <span data-i18n="school:-u">SCHOOL:</span>
                                <select name="attr_spellschool">
                                    <option value="abjuration" data-i18n="abjuration">Abjuration</option>
                                    <option value="conjuration" data-i18n="conjuration">Conjuration</option>
                                    <option value="divination" data-i18n="divination">Divination</option>
                                    <option value="enchantment" data-i18n="enchantment">Enchantment</option>
                                    <option value="evocation" data-i18n="evocation">Evocation</option>
                                    <option value="illusion" data-i18n="illusion">Illusion</option>
                                    <option value="necromancy" data-i18n="necromancy">Necromancy</option>
                                    <option value="transmutation" data-i18n="transmutation">Transmutation</option>
                                </select>
                                <input type="checkbox" name="attr_spellritual" value="{{ritual=1}}">
                                <span data-i18n="ritual-u">RITUAL</span>
                            </div>
                            <div class="row">
                                <span data-i18n="casting-time:-u">CASTING TIME:</span>
                                <input type="text" name="attr_spellcastingtime">
                            </div>
                            <div class="row">
                                <span data-i18n="range:-u">RANGE:</span>
                                <input type="text" name="attr_spellrange">
                            </div>
                            <div class="row">
                                <span data-i18n="target:-u">TARGET:</span>
                                <input type="text" name="attr_spelltarget">
                            </div>
                            <input type="hidden" name="attr_spellcomp">
                            <div class="row">
                                <span data-i18n="components:-u">COMPONENTS:</span>
                                <input type="checkbox" name="attr_spellcomp_v" value="{{v=1}}" checked="checked">
                                <span data-i18n="spell-component-verbal">V</span>
                                <input type="checkbox" name="attr_spellcomp_s" value="{{s=1}}" checked="checked">
                                <span data-i18n="spell-component-somatic">S</span>
                                <input type="checkbox" name="attr_spellcomp_m" value="{{m=1}}" checked="checked">
                                <span data-i18n="spell-component-material">M</span>
                                <input type="text" name="attr_spellcomp_materials" placeholder="ruby dust worth 50gp" data-i18n-placeholder="ruby-dust-place">
                            </div>
                            <div class="row">
                                <input type="checkbox" name="attr_spellconcentration" value="{{concentration=1}}">
                                <span data-i18n="concentration-u">CONCENTRATION</span>
                            </div>
                            <div class="row">
                                <span data-i18n="duration:-u">DURATION:</span>
                                <input type="text" name="attr_spellduration">
                            </div>
                            <div class="row">
                                <span data-i18n="innate:-u">INNATE:</span>
                                <input type="text" name="attr_innate" placeholder="1/day" value="">
                            </div>
                            <div class="row">
                                <span data-i18n="output:-u">OUTPUT:</span>
                                <select name="attr_spelloutput">
                                    <option value="SPELLCARD" data-i18n="spellcard-u">SPELLCARD</option>
                                    <option value="ATTACK" data-i18n="attack-u">ATTACK</option>
                                </select>
                            </div>
                            <input type="hidden" class="spellattackinfoflag" name="attr_spelloutput">
                            <div class="spellattackinfo">
                                <div class="row">
                                    <span data-i18n="spell-atk:-u">SPELL ATTACK:</span>
                                    <select name="attr_spellattack">
                                        <option value="None" data-i18n="none">None</option>
                                        <option value="Melee" data-i18n="melee">Melee</option>
                                        <option value="Ranged" data-i18n="ranged">Ranged</option>
                                    </select>
                                </div>
                                <div class="row">
                                    <span data-i18n="damage:-u">DAMAGE:</span>
                                    <input type="text" name="attr_spelldamage" style="width: 50px;">
                                    <span data-i18n="type:-u">TYPE:</span>
                                    <input type="text" name="attr_spelldamagetype" style="width: 103px;">
                                </div>
                                <div class="row">
                                    <span data-i18n="damage2:-u">DAMAGE2:</span>
                                    <input type="text" name="attr_spelldamage2" style="width: 45px;">
                                    <span data-i18n="type:-u">TYPE:</span>
                                    <input type="text" name="attr_spelldamagetype2" style="width: 103px;">
                                </div>
                                <div class="row">
                                    <span data-i18n="healing:-u">HEALING:</span>
                                    <input type="text" name="attr_spellhealing" style="width: 45px;">
                                </div>
                                <div class="row">
                                    <input type="checkbox" name="attr_spelldmgmod" value="Yes">
                                    <span data-i18n="add-ability-mod-u">ADD ABILITY MOD TO DAMAGE OR HEALING</span>
                                </div>
                                <div class="row">
                                    <span data-i18n="cantrip-progression:-u">CANTRIP PROGRESSION</span>
                                    <select name="attr_spell_damage_progression">
                                        <option value="" selected="selected" data-i18n="none-u">NONE</option>
                                        <option value="Cantrip Dice" data-i18n="cantrip-dice-u">CANTRIP DICE</option>
                                        <option value="Cantrip Beam" data-i18n="cantrip-beam-u">CANTRIP BEAM</option>
                                    </select>
                                </div>
                                <div class="row">
                                    <span data-i18n="saving-throw:-u">SAVING THROW:</span>
                                    <select name="attr_spellsave">
                                        <option value="" selected="selected" data-i18n="none-u">NONE</option>
                                        <option value="Strength" data-i18n="str-u">STR</option>
                                        <option value="Dexterity" data-i18n="dex-u">DEX</option>
                                        <option value="Constitution" data-i18n="con-u">CON</option>
                                        <option value="Intelligence" data-i18n="int-u">INT</option>
                                        <option value="Wisdom" data-i18n="wis-u">WIS</option>
                                        <option value="Charisma" data-i18n="cha-u">CHA</option>
                                    </select>
                                    <span data-i18n="effect:-u">EFFECT:</span>
                                    <input type="text" name="attr_spellsavesuccess" style="width: 78px;" placeholder="Half damage" data-i18n-placeholder="half-dmg-place">
                                </div>
                                <div class="row">
                                    <span data-i18n="at-higher-lvl-dmg:-u">HIGHER LVL CAST DMG:</span>
                                    <input type="text" name="attr_spellhldie" placeholder="1" style="width: 15px; text-align: right;">
                                    <select name="attr_spellhldietype">
                                        <option value="" selected="selected" data-i18n="none-u">NONE</option>
                                        <option value="d4">d4</option>
                                        <option value="d6">d6</option>
                                        <option value="d8">d8</option>
                                        <option value="d10">d10</option>
                                        <option value="d12">d12</option>
                                        <option value="d20">d20</option>
                                    </select>
                                    <span>+</span>
                                    <input type="text" name="attr_spellhlbonus" placeholder="0" style="width: 15px; text-align: center;">
                                </div>
                                <div class="row">
                                    <span data-i18n="include_spell_desc:-u">INCLUDE SPELL DESCRIPTION IN ATTACK:</span>
                                    <select name="attr_includedesc">
                                        <option value="off" selected="selected" data-i18n="off">Off</option>
                                        <option value="partial" data-i18n="partial">Partial</option>
                                        <option value="on" data-i18n="on">On</option>
                                    </select>
                                </div>
                            </div>
                            <div class="row">
                                <span data-i18n="description:-u">DESCRIPTION:</span>
                            </div>
                            <div class="row">
                                <textarea name="attr_spelldescription"></textarea>
                            </div>
                            <div class="row">
                                <span data-i18n="at-higher-lvl:-u">AT HIGHER LEVELS:</span>
                            </div>
                            <div class="row">
                                <textarea name="attr_spellathigherlevels" style="height: 36px; min-height: 36px;"></textarea>
                            </div>
                            <input type="hidden" name="attr_spellattackid">
                            <input type="hidden" name="attr_spelllevel" value="cantrip">
                        </div>
                        <div class="display">
                            <input type="hidden" name="attr_rollcontent" value="@{wtype}&{template:spell} {{level=@{spellschool} @{spelllevel}}}  {{name=@{spellname}}} {{castingtime=@{spellcastingtime}}} {{range=@{spellrange}}} {{target=@{spelltarget}}} @{spellcomp_v} @{spellcomp_s} @{spellcomp_m} {{material=@{spellcomp_materials}}} {{duration=@{spellduration}}} {{description=@{spelldescription}}} {{athigherlevels=@{spellathigherlevels}}} @{spellritual} {{innate=@{innate}}} @{spellconcentration} @{charname_output}">
                            <button class="spellcard" type="roll" name="roll_spell" value="@{rollcontent}">
                                <span class="spellname" name="attr_spellname"></span>
                                <input class="innate_flag" type="hidden" name="attr_innate" value="">
                                <span class="innate" name="attr_innate"></span>
                            </button>
                            <input type="hidden" class="spellritual" name="attr_spellritual" value="0">
                            <input type="hidden" class="spellconcentration" name="attr_spellconcentration" value="0">
                            <input type="hidden" class="v" name="attr_spellcomp_v" value="{{v=1}}">
                            <input type="hidden" class="s" name="attr_spellcomp_s" value="{{s=1}}">
                            <input type="hidden" class="m" name="attr_spellcomp_m" value="{{m=1}}">
                            <span class="spellritual" data-i18n="spell-ritual">R</span>
                            <span class="spellconcentration" data-i18n="spell-concentration">C</span>
                            <span class="componentscontainer">
                                <span class="v" data-i18n="spell-component-verbal">V</span>
                                <span class="s" data-i18n="spell-component-somatic">S</span>
                                <span class="m" data-i18n="spell-component-material">M</span>
                            </span>
                        </div>
                    </div>
                </fieldset>
            </div>
            
            <span class="spell-labels">
                <span data-i18n="slots_total-u" style="margin-right: 45px;">SLOTS TOTAL</span>
                <span data-i18n="slots_remaining-u">SLOTS REMAINING</span>
            </span>
            <div class="spell-level">
                <div class="level">
                    <span class="label">1</span>
                </div>
                <div class="total">
                    <span name="attr_lvl1_slots_total"></span>
                </div>
                <div class="expended">
                    <input type="number" name="attr_lvl1_slots_expended" value="0">
                </div>
            </div>
            <div class="spell-container">
                <fieldset class="repeating_spell-1">
                    <div class="spell">
                        <input class="options-flag" type="checkbox" name="attr_options-flag" checked="checked"><span>y</span>
                        <div class="options">
                            <div class="row">
                                <span data-i18n="name:-u">NAME:</span>
                                <input type="text" name="attr_spellname">
                                <input type="checkbox" name="attr_spellprepared" value="1" checked="checked">
                                <span data-i18n="prep-u">PREP</span>
                            </div>
                            <div class="row">
                                <span data-i18n="school:-u">SCHOOL:</span>
                                <select name="attr_spellschool">
                                    <option value="abjuration" data-i18n="abjuration">Abjuration</option>
                                    <option value="conjuration" data-i18n="conjuration">Conjuration</option>
                                    <option value="divination" data-i18n="divination">Divination</option>
                                    <option value="enchantment" data-i18n="enchantment">Enchantment</option>
                                    <option value="evocation" data-i18n="evocation">Evocation</option>
                                    <option value="illusion" data-i18n="illusion">Illusion</option>
                                    <option value="necromancy" data-i18n="necromancy">Necromancy</option>
                                    <option value="transmutation" data-i18n="transmutation">Transmutation</option>
                                </select>
                                <input type="checkbox" name="attr_spellritual" value="{{ritual=1}}">
                                <span data-i18n="ritual-u">RITUAL</span>
                            </div>
                            <div class="row">
                                <span data-i18n="casting-time:-u">CASTING TIME:</span>
                                <input type="text" name="attr_spellcastingtime">
                            </div>
                            <div class="row">
                                <span data-i18n="range:-u">RANGE:</span>
                                <input type="text" name="attr_spellrange">
                            </div>
                            <div class="row">
                                <span data-i18n="target:-u">TARGET:</span>
                                <input type="text" name="attr_spelltarget">
                            </div>
                            <input type="hidden" name="attr_spellcomp">
                            <div class="row">
                                <span data-i18n="components:-u">COMPONENTS:</span>
                                <input type="checkbox" name="attr_spellcomp_v" value="{{v=1}}" checked="checked">
                                <span data-i18n="spell-component-verbal">V</span>
                                <input type="checkbox" name="attr_spellcomp_s" value="{{s=1}}" checked="checked">
                                <span data-i18n="spell-component-somatic">S</span>
                                <input type="checkbox" name="attr_spellcomp_m" value="{{m=1}}" checked="checked">
                                <span data-i18n="spell-component-material">M</span>
                                <input type="text" name="attr_spellcomp_materials" placeholder="ruby dust worth 50gp" data-i18n-placeholder="ruby-dust-place">
                            </div>
                            <div class="row">
                                <input type="checkbox" name="attr_spellconcentration" value="{{concentration=1}}">
                                <span data-i18n="concentration-u">CONCENTRATION</span>
                            </div>
                            <div class="row">
                                <span data-i18n="duration:-u">DURATION:</span>
                                <input type="text" name="attr_spellduration">
                            </div>
                            <div class="row">
                                <span data-i18n="innate:-u">INNATE:</span>
                                <input type="text" name="attr_innate" placeholder="1/day" value="">
                            </div>
                            <div class="row">
                                <span data-i18n="output:-u">OUTPUT:</span>
                                <select name="attr_spelloutput">
                                    <option value="SPELLCARD" data-i18n="spellcard-u">SPELLCARD</option>
                                    <option value="ATTACK" data-i18n="attack-u">ATTACK</option>
                                </select>
                            </div>
                            <input type="hidden" class="spellattackinfoflag" name="attr_spelloutput">
                            <div class="spellattackinfo">
                                <div class="row">
                                    <span data-i18n="spell-atk:-u">SPELL ATTACK:</span>
                                    <select name="attr_spellattack">
                                        <option value="None" data-i18n="none">None</option>
                                        <option value="Melee" data-i18n="melee">Melee</option>
                                        <option value="Ranged" data-i18n="ranged">Ranged</option>
                                    </select>
                                </div>
                                <div class="row">
                                    <span data-i18n="damage:-u">DAMAGE:</span>
                                    <input type="text" name="attr_spelldamage" style="width: 50px;">
                                    <span data-i18n="type:-u">TYPE:</span>
                                    <input type="text" name="attr_spelldamagetype" style="width: 103px;">
                                </div>
                                <div class="row">
                                    <span data-i18n="damage2:-u">DAMAGE2:</span>
                                    <input type="text" name="attr_spelldamage2" style="width: 45px;">
                                    <span data-i18n="type:-u">TYPE:</span>
                                    <input type="text" name="attr_spelldamagetype2" style="width: 103px;">
                                </div>
                                <div class="row">
                                    <span data-i18n="healing:-u">HEALING:</span>
                                    <input type="text" name="attr_spellhealing" style="width: 45px;">
                                </div>
                                <div class="row">
                                    <input type="checkbox" name="attr_spelldmgmod" value="Yes">
                                    <span data-i18n="add-ability-mod-u">ADD ABILITY MOD TO DAMAGE OR HEALING</span>
                                </div>
                                <div class="row">
                                    <span data-i18n="saving-throw:-u">SAVING THROW:</span>
                                    <select name="attr_spellsave">
                                        <option value="" selected="selected" data-i18n="none-u">NONE</option>
                                        <option value="Strength" data-i18n="str-u">STR</option>
                                        <option value="Dexterity" data-i18n="dex-u">DEX</option>
                                        <option value="Constitution" data-i18n="con-u">CON</option>
                                        <option value="Intelligence" data-i18n="int-u">INT</option>
                                        <option value="Wisdom" data-i18n="wis-u">WIS</option>
                                        <option value="Charisma" data-i18n="cha-u">CHA</option>
                                    </select>
                                    <span data-i18n="effect:-u">EFFECT:</span>
                                    <input type="text" name="attr_spellsavesuccess" style="width: 78px;" placeholder="Half damage" data-i18n-placeholder="half-dmg-place">
                                </div>
                                <div class="row">
                                    <span data-i18n="at-higher-lvl-dmg:-u">HIGHER LVL CAST DMG:</span>
                                    <input type="text" name="attr_spellhldie" placeholder="1" style="width: 15px; text-align: right;">
                                    <select name="attr_spellhldietype">
                                        <option value="" selected="selected" data-i18n="none-u">NONE</option>
                                        <option value="d4">d4</option>
                                        <option value="d6">d6</option>
                                        <option value="d8">d8</option>
                                        <option value="d10">d10</option>
                                        <option value="d12">d12</option>
                                        <option value="d20">d20</option>
                                    </select>
                                    <span>+</span>
                                    <input type="text" name="attr_spellhlbonus" placeholder="0" style="width: 15px; text-align: center;">
                                </div>
                                <div class="row">
                                    <span data-i18n="include_spell_desc:-u">INCLUDE SPELL DESCRIPTION IN ATTACK:</span>
                                    <select name="attr_includedesc">
                                        <option value="off" selected="selected" data-i18n="off">Off</option>
                                        <option value="partial" data-i18n="partial">Partial</option>
                                        <option value="on" data-i18n="on">On</option>
                                    </select>
                                </div>
                            </div>
                            <div class="row">
                                <span data-i18n="description:-u">DESCRIPTION:</span>
                            </div>
                            <div class="row">
                                <textarea name="attr_spelldescription"></textarea>
                            </div>
                            <div class="row">
                                <span data-i18n="at-higher-lvl:-u">AT HIGHER LEVELS:</span>
                            </div>
                            <div class="row">
                                <textarea name="attr_spellathigherlevels" style="height: 36px; min-height: 36px;"></textarea>
                            </div>
                            <input type="hidden" name="attr_spellattackid">
                            <input type="hidden" name="attr_spelllevel" value="1">
                        </div>
                        <div class="display">
                            <input type="hidden" name="attr_rollcontent" value="@{wtype}&{template:spell} {{level=@{spellschool} @{spelllevel}}}  {{name=@{spellname}}} {{castingtime=@{spellcastingtime}}} {{range=@{spellrange}}} {{target=@{spelltarget}}} @{spellcomp_v} @{spellcomp_s} @{spellcomp_m} {{material=@{spellcomp_materials}}} {{duration=@{spellduration}}} {{description=@{spelldescription}}} {{athigherlevels=@{spellathigherlevels}}} @{spellritual} {{innate=@{innate}}} @{spellconcentration} @{charname_output}">
                            <button class="spellcard" type="roll" name="roll_spell" value="@{rollcontent}">
                                <input type="hidden" name="attr_spellprepared" value="1"><span class="prep"></span>
                                <span class="spellname" name="attr_spellname"></span>
                                <input class="innate_flag" type="hidden" name="attr_innate" value="">
                                <span class="innate" name="attr_innate"></span>
                            </button>
                            <input type="hidden" class="spellritual" name="attr_spellritual" value="0">
                            <input type="hidden" class="spellconcentration" name="attr_spellconcentration" value="0">
                            <input type="hidden" class="v" name="attr_spellcomp_v" value="{{v=1}}">
                            <input type="hidden" class="s" name="attr_spellcomp_s" value="{{s=1}}">
                            <input type="hidden" class="m" name="attr_spellcomp_m" value="{{m=1}}">
                            <span class="spellritual" data-i18n="spell-ritual">R</span>
                            <span class="spellconcentration" data-i18n="spell-concentration">C</span>
                            <span class="componentscontainer">
                                <span class="v" data-i18n="spell-component-verbal">V</span>
                                <span class="s" data-i18n="spell-component-somatic">S</span>
                                <span class="m" data-i18n="spell-component-material">M</span>
                            </span>
                        </div>
                    </div>
                </fieldset>
            </div>
            
            <div class="spell-level">
                <div class="level">
                    <span class="label">2</span>
                </div>
                <div class="total">
                    <span name="attr_lvl2_slots_total"></span>
                </div>
                <div class="expended">
                    <input type="number" name="attr_lvl2_slots_expended" value="0">
                </div>
            </div>
            <div class="spell-container">
                <fieldset class="repeating_spell-2">
                    <div class="spell">
                        <input class="options-flag" type="checkbox" name="attr_options-flag" checked="checked"><span>y</span>
                        <div class="options">
                            <div class="row">
                                <span data-i18n="name:-u">NAME:</span>
                                <input type="text" name="attr_spellname">
                                <input type="checkbox" name="attr_spellprepared" value="1" checked="checked">
                                <span data-i18n="prep-u">PREP</span>
                            </div>
                            <div class="row">
                                <span data-i18n="school:-u">SCHOOL:</span>
                                <select name="attr_spellschool">
                                    <option value="abjuration" data-i18n="abjuration">Abjuration</option>
                                    <option value="conjuration" data-i18n="conjuration">Conjuration</option>
                                    <option value="divination" data-i18n="divination">Divination</option>
                                    <option value="enchantment" data-i18n="enchantment">Enchantment</option>
                                    <option value="evocation" data-i18n="evocation">Evocation</option>
                                    <option value="illusion" data-i18n="illusion">Illusion</option>
                                    <option value="necromancy" data-i18n="necromancy">Necromancy</option>
                                    <option value="transmutation" data-i18n="transmutation">Transmutation</option>
                                </select>
                                <input type="checkbox" name="attr_spellritual" value="{{ritual=1}}">
                                <span data-i18n="ritual-u">RITUAL</span>
                            </div>
                            <div class="row">
                                <span data-i18n="casting-time:-u">CASTING TIME:</span>
                                <input type="text" name="attr_spellcastingtime">
                            </div>
                            <div class="row">
                                <span data-i18n="range:-u">RANGE:</span>
                                <input type="text" name="attr_spellrange">
                            </div>
                            <div class="row">
                                <span data-i18n="target:-u">TARGET:</span>
                                <input type="text" name="attr_spelltarget">
                            </div>
                            <input type="hidden" name="attr_spellcomp">
                            <div class="row">
                                <span data-i18n="components:-u">COMPONENTS:</span>
                                <input type="checkbox" name="attr_spellcomp_v" value="{{v=1}}" checked="checked">
                                <span data-i18n="spell-component-verbal">V</span>
                                <input type="checkbox" name="attr_spellcomp_s" value="{{s=1}}" checked="checked">
                                <span data-i18n="spell-component-somatic">S</span>
                                <input type="checkbox" name="attr_spellcomp_m" value="{{m=1}}" checked="checked">
                                <span data-i18n="spell-component-material">M</span>
                                <input type="text" name="attr_spellcomp_materials" placeholder="ruby dust worth 50gp" data-i18n-placeholder="ruby-dust-place">
                            </div>
                            <div class="row">
                                <input type="checkbox" name="attr_spellconcentration" value="{{concentration=1}}">
                                <span data-i18n="concentration-u">CONCENTRATION</span>
                            </div>
                            <div class="row">
                                <span data-i18n="duration:-u">DURATION:</span>
                                <input type="text" name="attr_spellduration">
                            </div>
                            <div class="row">
                                <span data-i18n="innate:-u">INNATE:</span>
                                <input type="text" name="attr_innate" placeholder="1/day" value="">
                            </div>
                            <div class="row">
                                <span data-i18n="output:-u">OUTPUT:</span>
                                <select name="attr_spelloutput">
                                    <option value="SPELLCARD" data-i18n="spellcard-u">SPELLCARD</option>
                                    <option value="ATTACK" data-i18n="attack-u">ATTACK</option>
                                </select>
                            </div>
                            <input type="hidden" class="spellattackinfoflag" name="attr_spelloutput">
                            <div class="spellattackinfo">
                                <div class="row">
                                    <span data-i18n="spell-atk:-u">SPELL ATTACK:</span>
                                    <select name="attr_spellattack">
                                        <option value="None" data-i18n="none">None</option>
                                        <option value="Melee" data-i18n="melee">Melee</option>
                                        <option value="Ranged" data-i18n="ranged">Ranged</option>
                                    </select>
                                </div>
                                <div class="row">
                                    <span data-i18n="damage:-u">DAMAGE:</span>
                                    <input type="text" name="attr_spelldamage" style="width: 50px;">
                                    <span data-i18n="type:-u">TYPE:</span>
                                    <input type="text" name="attr_spelldamagetype" style="width: 103px;">
                                </div>
                                <div class="row">
                                    <span data-i18n="damage2:-u">DAMAGE2:</span>
                                    <input type="text" name="attr_spelldamage2" style="width: 45px;">
                                    <span data-i18n="type:-u">TYPE:</span>
                                    <input type="text" name="attr_spelldamagetype2" style="width: 103px;">
                                </div>
                                <div class="row">
                                    <span data-i18n="healing:-u">HEALING:</span>
                                    <input type="text" name="attr_spellhealing" style="width: 45px;">
                                </div>
                                <div class="row">
                                    <input type="checkbox" name="attr_spelldmgmod" value="Yes">
                                    <span data-i18n="add-ability-mod-u">ADD ABILITY MOD TO DAMAGE OR HEALING</span>
                                </div>
                                <div class="row">
                                    <span data-i18n="saving-throw:-u">SAVING THROW:</span>
                                    <select name="attr_spellsave">
                                        <option value="" selected="selected" data-i18n="none-u">NONE</option>
                                        <option value="Strength" data-i18n="str-u">STR</option>
                                        <option value="Dexterity" data-i18n="dex-u">DEX</option>
                                        <option value="Constitution" data-i18n="con-u">CON</option>
                                        <option value="Intelligence" data-i18n="int-u">INT</option>
                                        <option value="Wisdom" data-i18n="wis-u">WIS</option>
                                        <option value="Charisma" data-i18n="cha-u">CHA</option>
                                    </select>
                                    <span data-i18n="effect:-u">EFFECT:</span>
                                    <input type="text" name="attr_spellsavesuccess" style="width: 78px;" placeholder="Half damage" data-i18n-placeholder="half-dmg-place">
                                </div>
                                <div class="row">
                                    <span data-i18n="at-higher-lvl-dmg:-u">HIGHER LVL CAST DMG:</span>
                                    <input type="text" name="attr_spellhldie" placeholder="1" style="width: 15px; text-align: right;">
                                    <select name="attr_spellhldietype">
                                        <option value="" selected="selected" data-i18n="none-u">NONE</option>
                                        <option value="d4">d4</option>
                                        <option value="d6">d6</option>
                                        <option value="d8">d8</option>
                                        <option value="d10">d10</option>
                                        <option value="d12">d12</option>
                                        <option value="d20">d20</option>
                                    </select>
                                    <span>+</span>
                                    <input type="text" name="attr_spellhlbonus" placeholder="0" style="width: 15px; text-align: center;">
                                </div>
                                <div class="row">
                                    <span data-i18n="include_spell_desc:-u">INCLUDE SPELL DESCRIPTION IN ATTACK:</span>
                                    <select name="attr_includedesc">
                                        <option value="off" selected="selected" data-i18n="off">Off</option>
                                        <option value="partial" data-i18n="partial">Partial</option>
                                        <option value="on" data-i18n="on">On</option>
                                    </select>
                                </div>
                            </div>
                            <div class="row">
                                <span data-i18n="description:-u">DESCRIPTION:</span>
                            </div>
                            <div class="row">
                                <textarea name="attr_spelldescription"></textarea>
                            </div>
                            <div class="row">
                                <span data-i18n="at-higher-lvl:-u">AT HIGHER LEVELS:</span>
                            </div>
                            <div class="row">
                                <textarea name="attr_spellathigherlevels" style="height: 36px; min-height: 36px;"></textarea>
                            </div>
                            <input type="hidden" name="attr_spellattackid">
                            <input type="hidden" name="attr_spelllevel" value="2">
                        </div>
                        <div class="display">
                            <input type="hidden" name="attr_rollcontent" value="@{wtype}&{template:spell} {{level=@{spellschool} @{spelllevel}}}  {{name=@{spellname}}} {{castingtime=@{spellcastingtime}}} {{range=@{spellrange}}} {{target=@{spelltarget}}} @{spellcomp_v} @{spellcomp_s} @{spellcomp_m} {{material=@{spellcomp_materials}}} {{duration=@{spellduration}}} {{description=@{spelldescription}}} {{athigherlevels=@{spellathigherlevels}}} @{spellritual} {{innate=@{innate}}} @{spellconcentration} @{charname_output}">
                            <button class="spellcard" type="roll" name="roll_spell" value="@{rollcontent}">
                                <input type="hidden" name="attr_spellprepared" value="1"><span class="prep"></span>
                                <span class="spellname" name="attr_spellname"></span>
                                <input class="innate_flag" type="hidden" name="attr_innate" value="">
                                <span class="innate" name="attr_innate"></span>
                            </button>
                            <input type="hidden" class="spellritual" name="attr_spellritual" value="0">
                            <input type="hidden" class="spellconcentration" name="attr_spellconcentration" value="0">
                            <input type="hidden" class="v" name="attr_spellcomp_v" value="{{v=1}}">
                            <input type="hidden" class="s" name="attr_spellcomp_s" value="{{s=1}}">
                            <input type="hidden" class="m" name="attr_spellcomp_m" value="{{m=1}}">
                            <span class="spellritual" data-i18n="spell-ritual">R</span>
                            <span class="spellconcentration" data-i18n="spell-concentration">C</span>
                            <span class="componentscontainer">
                                <span class="v" data-i18n="spell-component-verbal">V</span>
                                <span class="s" data-i18n="spell-component-somatic">S</span>
                                <span class="m" data-i18n="spell-component-material">M</span>
                            </span>
                        </div>
                    </div>
                </fieldset>
            </div>
            
        </div>
        <div class="col col2">
        
            <div class="spell-level">
                <div class="level">
                    <span class="label">3</span>
                </div>
                <div class="total">
                    <span name="attr_lvl3_slots_total"></span>
                </div>
                <div class="expended">
                    <input type="number" name="attr_lvl3_slots_expended" value="0">
                </div>
            </div>
            <div class="spell-container">
                <fieldset class="repeating_spell-3">
                    <div class="spell">
                        <input class="options-flag" type="checkbox" name="attr_options-flag" checked="checked"><span>y</span>
                        <div class="options">
                            <div class="row">
                                <span data-i18n="name:-u">NAME:</span>
                                <input type="text" name="attr_spellname">
                                <input type="checkbox" name="attr_spellprepared" value="1" checked="checked">
                                <span data-i18n="prep-u">PREP</span>
                            </div>
                            <div class="row">
                                <span data-i18n="school:-u">SCHOOL:</span>
                                <select name="attr_spellschool">