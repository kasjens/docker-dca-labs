# Lab 08: Eksamensforberedelse

**Varighed:** 20 minutter  
**Formål:** Final gennemgang og eksamentips

---

## 🎯 Du er Klar!

Tillykke! Du har gennemført alle tekniske labs. Dette modul forbereder dig til selve eksamen.

---

## 📋 DCA Eksamen Oversigt

| Aspekt | Detaljer |
|--------|----------|
| **Spørgsmål** | 55 |
| **Tid** | 90 minutter |
| **Format** | DOMC (Discrete Option Multiple Choice) |
| **Pris** | $199 USD |
| **Gyldighed** | 2 år |
| **Proctoring** | Online via Examity |

---

## ⚠️ DOMC Format - Kritisk at Forstå!

```
┌─────────────────────────────────────────────────────────────┐
│                     DOMC FORMAT                             │
│                                                             │
│  1. Spørgsmål vises                                         │
│  2. Options vises ÉN AD GANGEN                              │
│  3. Du svarer JA eller NEJ for hver option                  │
│  4. ⚠️ DU KAN IKKE GÅ TILBAGE!                              │
│  5. Nogle spørgsmål har FLERE korrekte svar                 │
│                                                             │
│  Strategi:                                                  │
│  • Læs spørgsmål grundigt FØR du ser options               │
│  • Tænk på svaret FØR hver option vises                    │
│  • Vær 100% sikker før du svarer - ingen fortrydelse!      │
└─────────────────────────────────────────────────────────────┘
```

---

## 📊 Domæne Vægt Gennemgang

```
┌─────────────────────────────────────────────────────────────┐
│ Domæne 1: Orchestration (Swarm)      ████████████████  25% │
│ Domæne 2: Image Creation & Registry  ████████████      20% │
│ Domæne 3: Installation & Config      ██████████        15% │
│ Domæne 4: Networking                 ██████████        15% │
│ Domæne 5: Security                   ██████████        15% │
│ Domæne 6: Storage & Volumes          ██████            10% │
└─────────────────────────────────────────────────────────────┘
```

---

## ❓ Øvelsesspørgsmål

### Spørgsmål 1: Swarm Quorum
```
Hvor mange manager nodes kan fejle i en 5-node manager cluster 
og stadig opretholde quorum?

Svar: 2 managers kan fejle
Quorum = (5/2)+1 = 3 nødvendige
```

### Spørgsmål 2: CMD vs ENTRYPOINT
```
Givet dette Dockerfile:
FROM alpine
ENTRYPOINT ["echo"]
CMD ["Hello"]

Output af: docker run myimage "World"
Svar: World
```

### Spørgsmål 3: Network Driver
```
Hvilken network driver til multi-host kommunikation i Swarm?
Svar: overlay
```

### Spørgsmål 4: Secret Placering
```
Hvor monteres Docker secrets i en container?
Svar: /run/secrets/<secret_name>
```

---

## ✅ Pre-Eksamen Tjekliste

```
□ Gennemgået alle 6 domæner
□ Øvet kommandoer hands-on
□ Forstår Swarm quorum (25% af eksamen!)
□ Kender CMD vs ENTRYPOINT forskel
□ Kender network drivers og anvendelser
□ Forstår secrets vs configs
□ Gennemgået Kubernetes basics (nyt i v1.5)
□ Øvet --format flag med Go templates
```

---

## 📅 Eksamensdags Tips

1. **Miljø:** Stille rum, ryddet skrivebord, godt internet
2. **ID:** Hav gyldigt ID klar
3. **Tid:** 55 spørgsmål på 90 min = ~1.6 min per spørgsmål
4. **DOMC:** Læs grundigt - INGEN mulighed for at gå tilbage!
5. **Fokus:** Swarm spørgsmål (25%) - flest point tilgængelige

---

## 🎉 Held og Lykke!

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│   🏆 DU KAN KLARE DET! 🏆                                   │
│                                                             │
│   Husk:                                                     │
│   • Bevar roen                                              │
│   • Læs spørgsmål grundigt                                  │
│   • Stol på din forberedelse                                │
│   • Fokuser på Swarm (25%)                                  │
│                                                             │
│   Held og lykke med din DCA eksamen! 🐳                     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```
