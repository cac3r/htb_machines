## HTB Machines

My [Hack The Box](https://www.hackthebox.com/) writeups and notes (**retired** machines only). 

Each machine folder has a raw working log, a clean report, and the attack chain diagram.


### Machines

| Machine | OS | Difficulty | Type | User | Root | Dependence | Time | Date | 
|---------|-----|-----------|------|----------|-------|------|-----|----|
| [Knife](./knife) | Linux | *(Very)* Easy | Unauthenticated | X | X | Solo | 0h 35min |2026-12-11
| [Escape](./escape) | Windows | Medium | Unauthenticated | X | X | Solo | 2h |2026-12-08
| [Certified](./certified) | Windows | Medium | Assumed Compromise | X | X | Solo | 2h 30min |2026-12-02
| [Sauna](./sauna) | Windows | Easy | Unauthenticated | X | X | Solo | 1h 50min |2026-11-30
| [Voleur](./voleur) | Windows | Medium | Assumed Compromise | X |   | Solo (+AI) | 4h 50min |2026-11-24
| [Administrator](./administrator) | Windows | Medium | Assumed Compromise | X | X | Solo | 2h 50min |2026-11-18
| [Builder](./builder) | Linux | Medium | Unauthenticated | X | X | Hint | 2h |2026-11-12
| [Multimaster](./multimaster) | Windows | Insane | Unauthenticated | X |   | Referenced | +10h |2026-11-09/10/11
| [Expressway](./expressway) | Linux | Easy | Unauthenticated | X | X | Hint | 1h 10min |2026-10-29
| [ServMon](./servmon) | Windows | Easy | Unauthenticated | X |   | Solo | 2h |2026-10-28
| [BoardLight](./boardlight) | Linux | Easy | Unauthenticated | X | X | Solo | 2h 30min |2026-10-16
| [Return](./return) | Windows | Easy | Unauthenticated | X | X | Solo | 2h 20min |2026-10-14
| [Blackfield](./blackfield) | Windows | Hard | Unauthenticated | X |   | Solo | 3h 55min |2026-10-05
| [Networked](./networked) | Linux | Easy | Unauthenticated | X | X | Hint | 3h 20min |2026-10-02
| [Titanic](./titanic) | Linux | Easy | Unauthenticated | X | X | Hint | 3h 25min |2026-09-25
| [CozyHosting](./cozyhosting) | Linux | Easy | Unauthenticated | X | X | Hint | 3h 45min |2026-09-24
| [Validation](./validation) | Linux | Easy | Unauthenticated | X | X | Hint | 2h 15min |2026-09-15
| [Union](./union) | Linux | Medium | Unauthenticated | X | X | Hint | 2h 40min |2026-09-13
| [Soccer](./soccer) | Linux | Easy | Unauthenticated | X | X | Referenced | 4h 5min |2026-09-09
| [Busqueda](./busqueda) | Linux | Easy | Unauthenticated | X | X | Referenced | 2h 10min |2026-09-08
| [TheFrizz](./TheFrizz) | Windows | Medium | Unauthenticated | X |   | Referenced | 4h |2026-09-01/09
| [Fluffy](./fluffy) | Windows | Easy | Assumed Compromise | X | X | Hint | 3h 55min |2026-08-30/31
| [EscapeTwo](./escapetwo) | Windows | Easy | Assumed Compromise | X | X | Referenced | 4h 20min |2026-08-24/25/26/27
| [TombWatcher](./tombwatcher) | Windows | Medium | Assumed Compromise | X | X | Referenced | 6h 15min |2026-08-20/21
| [Signed](./signed) | Windows | Medium | Assumed Compromise | X | X | Referenced | 3h 10min |2026-08-18


---

#### Dependence legend

How much outside help each box took:

- **Solo** — start to finish with my own methodology and research (no AI/walkthrough/video)
- **Hint** — got unstuck with writeup/video at a single point, just a hint for direction/debugging
- **Referenced** — followed a writeup/video at some point

*("Time" column represents active / hands on testing, excluding any break or non-testing time)*
#### Per-machine structure

```
MachineName/
├── README.md          # machine info, repo index, brief, techniques, lesson
├── testing.md         # raw working log
├── report.pdf         # simulated professional report
├── attack_chain.png   # attack chain diagram
└── screenshots/       # supporting screenshots
```
