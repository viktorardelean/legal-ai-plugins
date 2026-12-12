# Legal AI

Cercetare juridică românească pentru avocați, direct în Claude: jurisprudență românească și CEDO, decizii CNSC și legislație consolidată.

## Ce conține

- **Conectorul legal-ai**: caută și citește hotărâri, decizii CNSC și articole de lege. Se conectează din tab-ul Connectors al pluginului, cu contul primit de la Legal AI.
- **Skill-ul „Cercetare cu legal-ai”**: metoda de lucru. Ce instrument se folosește, cât se citește, cum se prezintă rezultatele (hotărârile obligatorii întâi, citate exacte, surse) și cum se folosesc într-un act.

## Folosire

În Claude Code: `/plugin install legal-ai --marketplace viktorardelean/legal-ai-plugins`

După instalare, cere în orice conversație, de exemplu: „caută jurisprudență privind clauzele abuzive în contractele de credit” sau „citește articolul 1271 din Codul civil”.

## Date

Întrebările și numerele de hotărâri ajung la serverul legal-ai (AWS eu-central-1). Serverul păstrează doar numărul de utilizări, 90 de zile.
