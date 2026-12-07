![cover](cover.svg)

# Farm-gate cold rooms in India

One of @driftnav's "startup ideas for every country" reels ([Part 12](https://www.instagram.com/reel/DeaqJsDRe29/)) picks India's cold chain and argues that the country doesn't lack cold storage so much as everything around it: pack-houses, pre-cooling and refrigerated trucks between the farm and the store. The data backs that up more strongly than I expected. I then modeled the reel's suggested fix, a shared solar cold room at the farm gate that farmers rent by the crate, and on storage fees alone it doesn't pay back. It starts to make sense only if the room is the first piece of a larger service that also packs, trucks and sells for farmers.

## What the reel gets right, and one number it doesn't

The reel is about a minute long. It says agriculture employs about 40% of India's workforce, that a big share of fruit and vegetables is lost, that existing cold storage mostly holds potatoes, and that solar cold rooms at the farm gate (like Ecozen's Ecofrost) help but the real bottleneck is financing pack-houses, ripening chambers and reefer trucks.

| Claim in the reel | What the evidence says | Verdict |
|---|---|---|
| Agriculture employs ~40% of the workforce | PLFS 2023-24: 46.1% of workers [14]. (A commenter read this "40%" as a food-loss figure; it isn't.) | Understated, if anything |
| On-screen table: losses of "40–50% of some crops" | The government-commissioned NABCONS 2022 study measured farm-to-market losses of 6–15% for fruits and 5–12% for vegetables; tomato 11.6%, guava 15.1% [1][2]. The 40–50% figure only appears when you stack retail and household waste on top, and the popular "40% of India's food is wasted" line has weak sourcing [13]. | Exaggerated for post-harvest loss |
| ~8,800 cold stores, ~40 million tonnes of capacity | Official count: 8,815 cold stores, 40.2 Mt (June 2025) [4]. The reel's exact 8,831 / 40.29 Mt figures may be a later update; I couldn't verify them. | Right order of magnitude |
| Capacity is mostly potatoes | 68% of capacity is used for potatoes (Crisil, ~2019); older studies put it near 90% [6][7] | Correct |
| Pack-houses, reefers and ripening chambers are the real gap | Against India Cooling Action Plan targets: cold storage 84% built, ripening chambers 11.6%, reefer vehicles 4.85%, pack-houses 1.05% [5] | Strongly supported |
| Ecozen already does rentable solar cold rooms | Ecofrost rooms are sold or leased; pay-per-crate service is run by partners like Oorja ("Oonnayan", Bihar) [8][10] | Correct |

The loss figure is the one I'd push back on. The honest number is smaller than the viral one and still very large. NABCONS (2022) estimates 7.4 Mt of fruit and 12.0 Mt of vegetables lost each year between farm and market [2], and ICRIER puts the cost of post-harvest losses across all agricultural produce at about INR 1.53 trillion (~$18.5 B) a year [3]. Most of the fruit and vegetable loss happens on the farm itself (for tomatoes, 8.4% at the farm against 3.3% at market [1]), which is exactly where a farm-gate cold room would sit.

## Built for potatoes

India's cold storage was built around one crop. Potatoes are harvested once a year, stored for months in large single-commodity warehouses (mostly in UP, West Bengal and Bihar) and need little else [6][7]. Fruits and vegetables need nearly the opposite: pre-cooling within hours of harvest, short holds, rooms that can take mixed produce, and a refrigerated ride to market. That's how an industry report can say cold storage is 84% of the way to its national target while pack-houses are at 1% and reefer trucks under 5% [5]. India's National Centre for Cold-chain Development reached the same conclusion years earlier, writing that the gap "is not as much due to a lack of cold storage capacity" as to the links around it [15].

The percentages in the diagram are progress toward the national targets:

```mermaid
flowchart LR
    F["Farm<br/>harvest"] -->|"no pre-cooling<br/>field heat stays in"| PH["Pack-house<br/>sort, grade, pre-cool<br/>1% built"]
    PH --> R["Reefer truck<br/>5% built"]
    R --> CS["Cold store<br/>84% built<br/>mostly potatoes"]
    CS --> RC["Ripening chamber<br/>12% built"]
    RC --> M["Market /<br/>retail"]
    F -.->|"what usually happens:<br/>sell same day at any price"| M
    style PH fill:#fde2e1,stroke:#c0392b,color:#111
    style R fill:#fde2e1,stroke:#c0392b,color:#111
    style CS fill:#e3f4e8,stroke:#27ae60,color:#111
```

## Who already rents cold space to farmers

Ecozen's Ecofrost is a 5–6 tonne solar cold room (5 kWp of panels, about 36 hours of thermal backup, 4–13 °C) that costs INR 12–15 lakh installed [8]. The company claimed more than 5,000 installs by 2022, and Ashden reports farmer profits up to 40% higher [10]. In Bihar, Oorja's "Oonnayan" service owns Ecofrost rooms at market gates; farmers buy an INR 1,000 membership card and then pay per crate per day [8][9]. Coolcrop in Gujarat runs usage-based solar cold rooms on farms, with an app that tracks crates in and out and estimates how much shelf life is left [11]. Celcius works on the trucking side, helping small transporters own refrigerated vehicles [16], which is the link the reel says is most underfunded.

The best public price benchmark I found isn't Indian. ColdHubs in Nigeria runs the same model at scale, with more than 50 hubs charging 100 naira (about INR 5) per 20 kg crate per day [12], and that's the tariff my model starts from, because no Indian operator publishes per-crate rates.

```mermaid
flowchart LR
    subgraph Hub["Farm-gate hub: one 5 t solar cold room"]
      CR["250 crate slots<br/>4–13 °C, solar + battery"]
    end
    Farmer -->|"crates in<br/>INR / crate / day"| CR
    CR -->|"sell on a better-price day"| Buyer["Trader / mandi / retailer"]
    Gov["Capital subsidy<br/>35–50%"] -->|"cuts capex"| Op["Operator"]
    Op -->|"runs + maintains"| CR
    Buyer -.->|"optional: commission on<br/>aggregated sales"| Op
    Op -.->|"next step: pooled reefer<br/>trucking + packing"| Buyer
```

## Does one room pay for itself?

[`code/cold_room_model.py`](code/cold_room_model.py) is a standard-library Python model of one shared 5-tonne room. Edit the `ASSUMPTIONS` dict and run it again to try other numbers.

```bash
python3 code/cold_room_model.py
```

Real output with the default assumptions:

```
Room: 5 t = 250 crates of 20 kg | net capex after 35% subsidy: INR 910,000

== Storage fees only
   revenue/yr INR 206,250  opex/yr INR 186,000  operating profit/yr INR 20,250
   10-yr NPV @ 12%: INR -871,578  payback: never (within 10 yrs)

== Storage + 3% aggregation commission
   revenue/yr INR 272,250  opex/yr INR 186,000  operating profit/yr INR 86,250
   10-yr NPV @ 12%: INR -498,663  payback: never (within 10 yrs)

Break-even storage tariff (fees only): INR 8.8/crate/day

10-yr NPV (INR lakh), storage fees only. Rows: tariff INR/crate/day, cols: avg occupancy
tariff        35%      55%      75%      90%
     3      -15.9    -13.4    -10.8     -8.9
     5      -13.0     -8.7     -4.5     -1.3
     8       -8.5     -1.7      5.1     10.1
    10       -5.5      2.9     11.4     17.8
    12       -2.6      7.6     17.8     25.4

Farmer view: one 20 kg crate of tomatoes at INR 15/kg (INR 300)
   store  3 days: fee INR 15 (5% of crate value); break-even price rise 0.0% after counting avoided farm loss
   store  7 days: fee INR 35 (12% of crate value); break-even price rise 3.3% after counting avoided farm loss
   store 14 days: fee INR 70 (23% of crate value); break-even price rise 15.0% after counting avoided farm loss
```

At farmer-friendly prices, it doesn't. With a 35% subsidy, a room charging INR 5 per crate per day at 55% average occupancy makes about INR 20,000 a year in operating profit on about INR 9 lakh of net capital, so it never pays back. It needs about INR 8.8 per crate per day at that occupancy, or 75% occupancy at INR 8, to clear a 12% cost of capital. A 3% commission on produce sold through the hub helps but doesn't close the gap.

Occupancy turns out to matter about as much as price. Harvests are seasonal and rooms sit empty between them, so a room that rotates through crops (tomato, then mango, grapes, flowers) at 75% occupancy works at INR 8 and a half-empty one doesn't. But the farmer side is more encouraging. For holds of 3 to 7 days, the spoilage a farmer avoids nearly covers the fee by itself. Long holds of cheap produce don't work, which points toward high-value crops like grapes, pomegranate, flowers and exotic vegetables, or toward charging by value and duration and not a flat rate per crate. The assumptions marked `(est.)` in the code are my own guesses, and the tariff is the biggest unknown.

This lines up with the reel's actual argument, that financing is the bottleneck. A rented fridge on its own is a thin business. And it gets better when the same hub does the things India is short of: sorting and packing (the pack-house), pooled reefer pickups and selling for the farmers. In that version the cold room is how the operator gets farmers in the door, and the subsidy (35–50%) plus keeping the room full across seasons decide whether that first step works. I'd also be careful with the "40% of food is wasted" line when pitching this; farm-to-market losses for fruit and vegetables are 5–15% per crop, which is still a market worth billions of dollars a year.

## What I'd check next

The model's biggest unknown is the real tariff, and talking to Oorja, Coolcrop or Ecozen about what they charge per crate and what occupancy they see would settle it. The next model I'd build is a cluster: several rooms run by one operator who shares a single reefer truck between them. And it would help to know how many of the 46% of Indian workers in agriculture grow perishables close enough to a road that a reefer could reach them.

## Sources
1. [FreshPlaza: India reports high guava and tomato losses](https://www.freshplaza.com/asia/article/9756104/india-reports-high-guava-and-tomato-losses/): NABCONS 2022 crop-level losses
2. [Lok Sabha answer on post-harvest losses](https://eparlib.sansad.in/bitstream/123456789/2984698/1/AU1773_tyKJYF.pdf): category ranges and tonnage, NABCONS vs CIPHET
3. [ICRIER Policy Brief 20](https://icrier.org/pdf/Policy_Brief_20.pdf): INR 1.53 trillion annual post-harvest loss
4. [IIR: NCCD reports 2.2% CAGR in cold storage capacity](https://iifiir.org/en/news/india-nccd-reports-a-2-2-compound-annual-growth-rate-in-cold-storage-capacity): 8,815 stores / 402.18 lakh MT (June 2025)
5. [Grant Thornton Bharat: India's cold chain, from storage to a chain](https://www.grantthornton.in/insights/thought-leadership/indias-cold-chain-infrastructure-from-storage-to-a-chain/): progress vs India Cooling Action Plan targets, first-mile argument
6. [IBEF: Cold storage capacity expands](https://www.ibef.org/news/cold-storage-capacity-expands-rs-21000-crore-investment-lined-up-by-2023): 68% of capacity used for potatoes
7. [FoodNavigator: "India's cold chain only fit to store potatoes"](https://www.foodnavigator.com/Article/2014/04/28/India-s-cold-chain-only-fit-to-store-potatoes/): older ~90% estimate
8. [pv magazine India: Solar-powered cold storage as a service](https://www.pv-magazine-india.com/2021/06/07/solar-powered-cold-storage-as-a-service): Oonnayan model, INR 12–15 lakh per 5 t, 35–50% subsidy, specs
9. [Gaon Connection: Solar cold storage in Muzaffarpur](https://www.gaonconnection.com/english/bihar-cold-storage-facilities-post-harvest-losses-base-empa-muzaffarpur-fruits-vegetables-farmers-incomes-solar-51450/articleshow/124940405.html): INR 1,000 membership + per-crate pricing
10. [Ashden: Ecozen Solutions](https://www.ashden.org/winners/ecozen-solutions): farmer profit gains up to 40%
11. [Solar Impulse: CoolCrop Technologies](https://solarimpulse.com/companies/coolcrop-technologies-private-limited): usage-based on-farm solar cold storage
12. [IFPRI: ColdHubs in Nigeria](https://www.ifpri.org/blog/coldhubs-addressing-crucial-problem-food-loss-nigeria-solar-powered-refrigeration): pay-as-you-store benchmark
13. [Deccan Herald: The wastage myth](https://www.deccanherald.com/opinion/wastage-myth-2370989): on the weak sourcing of the "40% wasted" figure
14. [Rural World: Dominance of agriculture prevails](https://www.ruralworld.co.in/building-institutions-for-farmers/dominance-of-agriculture-prevails-in-indian-economy): PLFS 2023-24, 46.1% of workers in agriculture
15. [IIR: The need for cold storage and reefer vehicles in India](https://iifiir.org/en/news/the-need-for-cold-storage-and-reefer-vehicles-in-india): NCCD gap assessment, pack-houses and reefers
16. [YourStory: Celcius raises seed round](https://yourstory.com/2021/05/cold-chain-startup-celcius-raises-seed-round): reefer logistics for small transporters

Started from [@driftnav's "Startup ideas for every country (Part 12)"](https://www.instagram.com/reel/DeaqJsDRe29/), October 13, 2026.
