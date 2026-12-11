# Kids Story Studio — build plan

Çocuğun kâğıda çizdiği karakterleri ve arka planları canlandırıp, yazılan hikâyeden sayfa metinli, sesli ve müzikli kısa bir animasyon videosu üreten uygulamanın **planı**. Kod yok; bu depo başka bir LLM'in (Claude, GPT, Gemini…) uygulamayı yazması için hazırlandı.

- Kerahat üretim sisteminin bütün kanal özellikleri çıkarılmış çıplak mimarisi.
- LLM, ses, müzik, depolama ve barındırma gibi her dış bağlantı bir **soketin (port)** arkasında; sağlayıcı `config/providers.yaml` içinden değişir.
- Üretim hattı Kids modülü: görüntü yapay zekâyla üretilmez, çocuğun çizimi oynatılır.

**Nasıl kullanılır:** bu depoyu kodlama yapan bir LLM'e ver ve şunu söyle:

> Read `AGENTS.md` and `PLAN.md`. Build milestone M0, then KD0, and stop for my decision.

---

A plan (no code) for an app that animates a child's paper drawings into a short story video with page text, narration and music. Written for an implementing LLM. Start with [`AGENTS.md`](AGENTS.md) and [`PLAN.md`](PLAN.md).

| File | Content |
|---|---|
| `PLAN.md` | Goal, scope, milestones, open choices |
| `AGENTS.md` | Hard rules and layout for the implementing LLM |
| `docs/01-architecture.md` | Layers, core, principles |
| `docs/02-ports.md` | Every port (socket) and its adapters |
| `docs/03-kids-pipeline.md` | Drawing → video, stage by stage |
| `docs/04-data-model.md` | SQLite schema |
| `docs/05-runs-and-approvals.md` | Runs, jobs, approval gates |
| `docs/06-motion-engine.md` | 2D skeletal engine specification and motion library |
| `docs/07-child-safety-and-data.md` | Child data and content rules |
| `docs/08-budget-guard.md` | Spend reservation and caps |
| `docs/09-what-was-stripped.md` | Kerahat parts removed |
| `docs/10-milestones.md` | Milestones and acceptance |
| `schemas/` | Scene script and rig JSON Schemas |
| `config/providers.example.yaml` | Provider selection example |
