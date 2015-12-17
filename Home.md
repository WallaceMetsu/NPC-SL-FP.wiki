`prontera,155,180,5	script	FL & SL	100,{
set .@n$,"^0000FF[ FP & SL ]^000000";
set .@time, 300000; // the buff last 5 minutes
mes .@n$;
mes "Olá "+strcharinfo(0)+",você";
mes "gostaria de receber FP e SL?";
switch(select("Sim:Não")) {
case 1:
switch ( basejob ) {
        skilleffect 234,0; sc_start SC_CP_WEAPON,500000,10;
        skilleffect 235,0; sc_start SC_CP_SHIELD,500000,10;
        skilleffect 236,0; sc_start SC_CP_ARMOR,500000,10;
        skilleffect 237,0; sc_start SC_CP_HELM,500000,10;
        case Job_Alchemist:                set .@spirit, 445; break;
        case Job_Monk:                    set .@spirit, 447; break;
        case Job_Star_Gladiator:        set .@spirit, 448; break;
        case Job_Sage:                    set .@spirit, 449; break;
        case Job_Crusader:                set .@spirit, 450; break;
        case Job_SuperNovice:            set .@spirit, 451; break;
        case Job_Knight:                set .@spirit, 452; break;
        case Job_Wizard:                set .@spirit, 453; break;
        case Job_Priest:                set .@spirit, 454; break;
        case Job_Bard: case Job_Dancer:    set .@spirit, 455; break;
        case Job_Rogue:                    set .@spirit, 456; break;
        case Job_Assassin:                set .@spirit, 457; break;
        case Job_Blacksmith:            set .@spirit, 458; break;
        case Job_Hunter:                set .@spirit, 460; break;
        case Job_Soul_Linker:            set .@spirit, 461; break;
        default:
            if ( upper == 1 && baselevel < 70 )
                set .@spirit, 494;
    }
    if ( .@spirit ) {
        sc_start4 sc_spirit, .@time, 5, .@spirit,0,0;
        skilleffect .@spirit, 5;
    }
case 2:
mes .@n$;
mes "Okay,Adeus!";
close;
}
mes .@n$;
mes
close;
}`