# TFE Agent Skills

Deze repository bevat de verzameling van agent skills die binnen theFactor.e (TFE) gebruikt mogen worden of in beoordeling zijn.

Agent skills kunnen nuttig zijn om AI-agents consistenter, sneller en effectiever te laten werken. Tegelijk vormen ze ook een security-risico. Een skill bestaat vaak uit instructies in Markdown en soms aanvullende scripts, bijvoorbeeld in Python of JavaScript. Afhankelijk van de permissies en mogelijkheden van de gebruikte agent kan dat ongewenst of onveilig gedrag veroorzaken.

Daarom geldt binnen TFE: **agent skills worden niet zomaar gebruikt. Eerst beoordelen, dan pas opnemen en gebruiken.**

## Doel van deze repository

Deze repository is bedoeld om:

- goedgekeurde agent skills centraal vast te leggen
- grip te houden op welke skills binnen TFE gebruikt mogen worden
- beoordeling en gebruiksvoorwaarden per skill herleidbaar te maken
- wildgroei aan lokale, ongecontroleerde skills te voorkomen

## Werkwijze

Een agent skill mag pas in deze repository worden opgenomen nadat deze is beoordeeld.

De pragmatische werkwijze is als volgt:

1. Een voorgestelde skill wordt aangemeld voor beoordeling.
2. Er wordt een eerste security assessment uitgevoerd.
3. Alleen bij een positieve uitkomst wordt de skill opgenomen in deze repository.
4. Eventuele randvoorwaarden voor gebruik worden vastgelegd bij de skill zelf.

Tot die tijd geldt: **niet gebruiken in TFE-context**.

## Beoordeling

De eerste beoordeling gebeurt pragmatisch, met ondersteuning van GitHub Copilot. Dat is nadrukkelijk een eerste stap, geen volledige garantie op veiligheid.

De beoordeling richt zich onder meer op:

- de aard van de instructies
- eventuele meegeleverde scripts
- mogelijke toegang tot bestanden, netwerk of externe systemen
- gedrag dat de skill stimuleert of automatiseert
- risico’s gegeven de permissies van de gebruikte agent

Meer context over de werkwijze en governance staat op de bijbehorende Confluence-pagina: **[Confluence - Audited MCP servers and agent skills](https://thefactore.atlassian.net/wiki/spaces/TFEHP/pages/404619272/MCP+servers+and+agent+skills)**

## Structuur van deze repository

Iedere skill krijgt zijn eigen map. Bijvoorbeeld:

```text
/
  skills/
    example-skill/
      README.md
      SKILL.md
      assessment.md
```

Per skill leggen we idealiter minimaal het volgende vast:

* de skill zelf
* korte beschrijving van doel en gebruik
* beoordelingsuitkomst
* eventuele randvoorwaarden of beperkingen
* datum van beoordeling

## Statussen

We hanteren voor agent skills de volgende statussen:

* `Nog niet beoordeeld`
* `Goedgekeurd`
* `Goedgekeurd onder voorwaarden`
* `Afgekeurd`

Alleen skills met status **Goedgekeurd** of **Goedgekeurd onder voorwaarden** horen in deze repository thuis als bruikbare skill.

## Belangrijk

Opname in deze repository betekent niet automatisch dat een skill altijd en overal gebruikt mag worden. Gebruik blijft afhankelijk van context, agent-permissies en eventuele aanvullende instructies of randvoorwaarden.

Bij twijfel: niet gebruiken, eerst bespreken.
