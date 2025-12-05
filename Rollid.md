# Töökorraldus GitHubis

See juhend selgitab kuidas kasutada GitHubi projekti haldamiseks.

---

## 1. Issues (ülesanded)

### Issue loomine

1. Mine **Issues** → **New issue**
2. Kirjuta selge pealkiri (nt "Loo temperatuurianduri skeem")
3. Lisa kirjeldus: mis vaja teha, kes vastutab, millal valmis
4. Lisa label: `etapp-1`, `etapp-2`, jne
5. Määra assignee (kes teeb)

### Issue sulgemine

Kui ülesanne on tehtud:
- Märgi kõik checkboxid ✓
- Kirjuta kommentaar: mis tehti
- Kliki **Close issue**

---

## 2. Projects board (Kanban)

### Tulbad

| Tulp | Tähendus |
|------|----------|
| **To Do** | Ülesanded mis tuleb teha |
| **In Progress** | Praegu töös |
| **Review** | Valmis, ootab ülevaatust |
| **Done** | Lõpetatud |

### Kuidas kasutada

1. Ava **Projects**
2. Lohista Issue'd õigesse tulpa
3. Uuenda iganädalaselt

---

## 3. Commits ja versioonihaldus

### Commit message'id

Kirjuta **selged ja kirjeldavad** sõnumid:

✅ Hea:
- `Lisa LED skeemi joonis`
- `Paranda temperatuuri lugemise koodi`
- `Uuenda komponentide nimekirja`

❌ Halb:
- `fix`
- `update`
- `test`

### Failistruktuur

```
projekt/
├── README.md              # Projekti ülevaade
├── docs/
│   ├── nouded.md         # Nõuded ja eesmärgid
│   ├── persoonad.md      # Persoonad ja stsenaariumid
│   ├── eelarve.md        # Kuluarvutus
│   ├── juhend.md         # Ehitusjuhend
│   └── testiraport.md    # Testimise tulemused
├── src/
│   ├── main.py           # Peamine kood (kui on)
│   └── config.json       # Seaded
├── schematics/
│   ├── layout.png        # Paigutussk eem
│   └── wiring.pdf        # Ühendusskeemid
└── images/
    └── photos/           # Fotod stendist
```

---

## 4. Iganädalane rutiin

### Esmaspäev - Nädala algus

- [ ] Koosolek (15-30 min):
  - Mis sai eelmisel nädalal tehtud?
  - Mis on sellel nädalal plaanis?
  - Kas on probleeme?
- [ ] Uuenda Projects board'i
- [ ] Loo uued Issues'd kui vaja

### Reede - Nädala lõpp

- [ ] Nädala kokkuvõte:
  - Lisa kommentaar peamisesse Issue'sse
  - Mis õnnestus? Mis ei õnnestunud?
- [ ] Planeeri järgmine nädal

---

## 5. Suhtlus

### Meeskonnasisene

- **Issues kommentaarid** - küsimused ja vastused
- **Projects board** - hetkeseisu nägemine
- Kokkuleppel: Discord, Teams, Slack vms

### Juhendajaga

- **GitHub Discussions** - ametlikud küsimused
- **E-post** - tähtsamad küsimused
- **Issues mention** - kasuta `@juhendaja` kui vaja tähelepanu

---

## 6. Wiki kasutamine

Wiki on projekti dokumentatsiooni keskus:

- **Home** - projekti ülevaade
- **Etapid** - mida millal teha
- **Rollid** - kes vastutab millegi eest
- **Hindamine** - kuidas hinnatakse
- **Töökorraldus** - see leht

### Wiki uuendamine

1. Mine **Wiki** → vali leht
2. Kliki **Edit**
3. Muuda teksti (Markdown)
4. **Save page**

---

## 7. Näpunäited

✅ **Tee sageli väikseid commit'e** - mitte üks suur commit projekti lõpus

✅ **Dokumenteeri jooksvalt** - ära jäta lõppu

✅ **Küsi abi varakult** - ära oota kuni kinni jääd

✅ **Kasuta checkboxe** - `- [ ]` Issues't kirjeldades

✅ **Lisa pildid** - skeemid, fotod, diagrammid

---

## Abi ja ressursid

- [GitHub Skills](https://skills.github.com/) - GitHubi õppimine
- [Markdown juhend](https://www.markdownguide.org/) - Wiki vormindamine
- [DigiTaru metoodika](https://web.htk.tlu.ee/digitaru/projekt/) - projekti raamistik
- Juhendaja - küsi kui midagi ebaselge!