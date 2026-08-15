# Letový stabilizátor (PD regulátor)

Simulátor stabilizace letové osy: osa má úhel **θ** a úhlovou rychlost **ω**, cílem je
ustálit obojí na nule. Web umí nasimulovat zvolený počet ticků (výchozích 120 při
60 snímcích/s) a vykreslit průběh obou hodnot v grafu.

**Spuštění:** otevřete `index.html` v prohlížeči (dvojklikem). Žádné závislosti, žádný
build — vše je v jednom souboru.

## Rovnice přepočtu za tick

Každý snímek (Δt = 1/60 s) se hodnoty přepočtou takto:

```
α = −Kp·θ − Kd·ω      řídicí úhlové zrychlení
ω ← ω + α·Δt          nejdřív rychlost (semi-implicitní Euler)
θ ← θ + ω·Δt          pak úhel — už s novou rychlostí
```

Pořadí je důležité: **nejdřív rychlost, pak úhel** (semi-implicitní Euler). Úhel se
posouvá už novou rychlostí, což je při pevném kroku výrazně stabilnější než obyčejný
explicitní Euler a nic to nestojí.

## Význam a ladění konstant

- **Kp** („pružina") — jak silně je úhel tažen zpět k nule. Vyšší Kp = rychlejší návrat.
- **Kd** („tlumič") — brzdí otáčení, aby osa nekmitala.

| Volba Kd | Chování |
|---|---|
| Kd < 2·√Kp (podtlumeno) | překmitne přes nulu a kmitá |
| **Kd = 2·√Kp (kritické tlumení)** | **nejrychlejší návrat bez překmitu — doporučeno** |
| Kd > 2·√Kp (přetlumeno) | bez překmitu, ale zbytečně pomalé „plavání" |

Doporučený start: **Kp = 60, Kd = 2·√60 ≈ 15,5** — z výchylky 45° se osa ustálí na 1 %
za ~55 ticků (0,92 s) bez překmitu. Rovnice jsou lineární, takže jednotky nehrají roli
(stupně i radiány fungují stejně).

## Stabilita diskrétní simulace

Při pevném kroku Δt nesmí být zisky libovolně velké, jinak simulace numericky
diverguje. Podmínky (pro výše uvedené pořadí aktualizací):

```
Kp > 0        Kd·Δt < 2        Kp·Δt² + 2·Kd·Δt < 4
```

Při 60 FPS a kritickém tlumení to znamená zhruba **Kp < 2470**. Pozor: při nižších FPS
(větším Δt) se hranice úměrně snižuje — u fixního timestepu ve hře si podmínku ověřte
pro svůj skutečný Δt. Simulátor na porušení podmínky upozorní a divergující běh ukončí.

## Použití ve vlastní herní smyčce

```
// každý snímek, dt = pevný krok (např. 1/60)
alpha = -Kp * theta - Kd * omega;
omega += alpha * dt;
theta += omega * dt;
```

Pokud motor omezuje maximální moment, stačí `alpha` před integrací oříznout
(`clamp(alpha, -aMax, aMax)`) — regulátor zůstane stabilní, jen se návrat prodlouží.
