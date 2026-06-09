# Osobný knowledge graph — Klára Mezzeyová

## Prehľad
Tento diagram zobrazuje hlavné oblasti osobného knowledge graphu: hodnoty, záujmy, šport, práca, vzdelanie, miesta, bývanie, sociálny život a zručnosti.

```mermaid
graph TD
    A[Klára Mezzeyová]

    %% Hodnoty
    A --> V1[Úprimnosť]
    A --> V2[Zodpovednosť]
    A --> V3[Rešpekt]
    A --> V4[Pokora]

    %% Identita
    A --> T1[Spoločenský typ]

    %% Záujmy
    A --> I1[Tvorba]
    A --> I2[Fotografovanie]
    A --> I3[Úprava fotografií]
    A --> I4[Sociálne siete]
    A --> I5[Kreativita]
    A --> I6[Dizajn]
    A --> I7[Financie]
    A --> I8[Investície]
    A --> I9[Digitálny marketing]
    A --> I10[Moderné technológie]
    A --> I11[Digitálne nástroje]
    A --> I12[Zlepšovanie procesov]

    %% Šport a aktivity
    A --> S1[Reset hlavy]
    A --> S2[Futbal]
    A --> S3[Karate]
    A --> S4[Violončelo]
    A --> S5[Spev]
    A --> S6[Hudobná teória]
    A --> S7[Dramatický krúžok]

    %% Práca a ambície
    A --> W1[Finančná spoločnosť v Calgary]
    A --> W2[Compliance na akciovom trhu]
    A --> W3[Tvorca obsahu na sociálnych sieťach]
    A --> W4[Vlastné podnikanie]

    %% Vzdelanie
    A --> E1[Hotelová akadémia Ľudovíta Wintera v Piešťanoch]
    A --> E2[Cestovný ruch a turizmus]
    A --> E3[Vysoká škola obchodná v Prahe]

    %% Miesta
    A --> P1[Tenerife]
    A --> P2[Kanada]

    %% Bývanie
    A --> H1[Dvojizbový mezonetový byt]
    A --> H2[Sedačka v obývačke]

    %% Sociálny život
    A --> C1[Rodinné oslavy]
    A --> C2[Konferencie]
    A --> C3[Semináre]
    A --> C4[Teambuildingy]

    %% Zručnosti
    A --> K1[Pracovať samostatne]
    A --> K2[Pracovať tímovo]
    A --> K3[Rýchlo sa adaptovať]
    A --> K4[Efektívne plánovať čas]

    class A root;

    class V1,V2,V3,V4 values;
    class T1 identity;
    class I1,I2,I3,I4,I5,I6,I7,I8,I9,I10,I11,I12 interests;
    class S1,S2,S3,S4,S5,S6,S7 sports;
    class W1,W2,W3,W4 work;
    class E1,E2,E3 education;
    class P1,P2 places;
    class H1,H2 home;
    class C1,C2,C3,C4 social;
    class K1,K2,K3,K4 skills;

    classDef root fill:#1f2937,color:#ffffff,stroke:#111827,stroke-width:2px;
    classDef values fill:#fef3c7,color:#111827,stroke:#f59e0b;
    classDef identity fill:#e5e7eb,color:#111827,stroke:#6b7280;
    classDef interests fill:#dbeafe,color:#111827,stroke:#3b82f6;
    classDef sports fill:#dcfce7,color:#111827,stroke:#22c55e;
    classDef work fill:#ede9fe,color:#111827,stroke:#8b5cf6;
    classDef education fill:#fde2e8,color:#111827,stroke:#ec4899;
    classDef places fill:#cffafe,color:#111827,stroke:#06b6d4;
    classDef home fill:#f3e8ff,color:#111827,stroke:#a855f7;
    classDef social fill:#fee2e2,color:#111827,stroke:#ef4444;
    classDef skills fill:#ccfbf1,color:#111827,stroke:#14b8a6;
