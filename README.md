# Letový stabilizátor (PD regulátor se zpožděním motoru)

Simulátor stabilizace letové osy: osa má úhel **θ** a úhlovou rychlost **ω**, cílem je
ustálit obojí na nule. Motor navíc reaguje s nastavitelným **zpožděním X ticků**
(dopravní zpoždění — povel se vykoná až o X snímků později). Web umí nasimulovat
zvolený počet ticků při 60 snímcích/s a vykreslit průběh obou hodnot v grafu.

**Spuštění:** otevřete `index.html` v prohlížeči (dvojklikem). Žádné závislosti, žádný
build — vše je v jednom souboru.

## Rovnice přepočtu za tick

Každý snímek (Δt = 1/60 s) se hodnoty přepočtou takto:

```
c = −Kp·θ − Kd·ω      povel regulátoru (z aktuálního stavu)
α = c[t − X]          motor vykoná povel o X ticků starší
ω ← ω + α·Δt          nejdřív rychlost (semi-implicitní Euler)
θ ← θ + ω·Δt          pak úhel — už s novou rychlostí
```

Prvních X ticků žádný povel ještě nedorazil, takže motor stojí (α = 0). Pořadí
aktualizací je důležité: **nejdřív rychlost, pak úhel** (semi-implicitní Euler) — úhel
se posouvá už novou rychlostí, což je při pevném kroku výrazně stabilnější než obyčejný
explicitní Euler a nic to nestojí.

## Význam a ladění konstant

- **Kp** („pružina") — jak silně je úhel tažen zpět k nule. Vyšší Kp = rychlejší návrat.
- **Kd** („tlumič") — brzdí otáčení, aby osa nekmitala.

| Volba Kd | Chování |
|---|---|
| Kd < 2·√Kp (podtlumeno) | překmitne přes nulu a kmitá |
| **Kd = 2·√Kp (kritické tlumení)** | **nejrychlejší návrat bez překmitu — doporučeno** |
| Kd > 2·√Kp (přetlumeno) | bez překmitu, ale zbytečně pomalé „plavání" |

Rovnice jsou lineární, takže jednotky nehrají roli (stupně i radiány fungují stejně).

## Zpoždění motoru a stabilita

Zpoždění je pro stabilitu zásadní: regulátor reaguje na X ticků starý stav, takže
příliš „tuhé" nastavení se rozkmitá a kmity rostou. Maximální stabilní Kp (při
kritickém tlumení, 60 FPS) padá se zpožděním velmi rychle:

| Zpoždění X [ticky] | 0 | 1 | 2 | 4 | 8 | 16 | 30 |
|---|---|---|---|---|---|---|---|
| max. stabilní Kp | ≈ 2470 | ≈ 580 | ≈ 220 | ≈ 72 | ≈ 21 | ≈ 5,8 | ≈ 1,8 |

Doporučený start při X = 8: **Kp = 10, Kd = 2·√10 ≈ 6,32** — z výchylky 45° se osa
ustálí na 1 % za ~133 ticků (2,22 s) bez překmitu. Rychleji to při tomto zpoždění
nejde: nejlepší dosažitelné ustálení je ~125 ticků (Kp = 11). Bez zpoždění (X = 0)
je dobrý start Kp = 60 (ustálení ~55 ticků).

Bez zpoždění má stabilita uzavřený tvar: `Kp > 0`, `Kd·Δt < 2`,
`Kp·Δt² + 2·Kd·Δt < 4`. Se zpožděním uzavřený tvar není — aplikace proto stabilitu
ověřuje zkušebním během (soustava je lineární, stačí porovnat obálku |θ| na začátku
a na konci) a na nestabilní kombinaci upozorní. Divergující běh se bezpečně ukončí
a graf ukáže průběh do toho okamžiku.

Pozor: při nižších FPS (větším Δt) se všechny hranice úměrně snižují — u fixního
timestepu ve hře si stabilitu ověřte pro svůj skutečný Δt.

## Použití ve vlastní herní smyčce

```
// každý snímek, dt = pevný krok (např. 1/60), queue = fronta povelů
queue.push(-Kp * theta - Kd * omega);
alpha = queue.length > X ? queue.shift() : 0;   // povel starý X ticků
omega += alpha * dt;
theta += omega * dt;
```

S X = 0 se fronta chová jako přímé předání povelu (stejný výsledek jako bez fronty).
Pokud motor omezuje maximální moment, stačí `alpha` před integrací oříznout
(`clamp(alpha, -aMax, aMax)`) — regulátor zůstane stabilní, jen se návrat prodlouží.
