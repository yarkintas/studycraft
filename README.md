# Academic Study Tactics

> **A universal, discipline-agnostic AI agent skill containing 22 battle-tested study, exam-preparation, and oral-defense tactics — works across STEM, computing, medicine, law, economics, business, and humanities in any language.**
>
> **Üniversite ve kendi kendine çalışma süreçlerinde her bölüm ve dilde kullanılabilen, kanıtlanmış 22 ders çalışma, sınav hazırlığı ve sözlü savunma taktiğini içeren evrensel AI agent skill paketi.**

---

## English

### Why This Skill Exists
Most AI tutors dump passive walls of text and generic textbook definitions. **Academic Study Tactics** turns any AI coding or chat agent into an active, exam-strategic study coach that adapts to your instructor's exact conventions, surfaces real exam traps, runs interactive micro-quizzes, and builds format-specific study guides.

### Compatible Agents
Follows the open `SKILL.md` standard (progressive disclosure with `references/`):
- Antigravity · Claude Code · Cursor · Gemini CLI · Codex · Windsurf (and any agent supporting `.agents/skills/` or `npx skills`)

### What's Inside (6 Phases · 22 Tactics)
1. **Pre-Study Triage & Planning** — Source mapping, instructor-convention locking, rough-note repair & syllabus gap analysis, time-boxed countdown planning.
2. **Concept Mastery** — Intuition/analogy first, zero-skipped-step full traces, 5-second decision maps & mechanical shortcuts, master comparison matrices, visual concept ladders.
3. **Trap Hunting & Error Immunity** — Visible `⚠️ Exam Trap` callouts, concrete counterexample disproof, personal `🛡️ Exam-Room Golden Checks` error shield.
4. **Active Recall & Exam Simulation** — Socratic micro-quiz & visual correction loop, trap-engineered mock exams (distractors built from real errors), unaided timed simulation (no-IDE / closed-book / rubric-timed).
5. **Exam-Mode Deliverables** — Reference-sheet audit (`🟢 ON SHEET / 🔴 NOT ON SHEET`), open-book 5-second rapid-lookup index, last-hour low-fatigue checklist.
6. **Oral Defense & Presentations** — Deviation/design rationale audit, custom-parameter trace walkthrough, high-multiplier deep-"Why" questions, bilingual presentation Q&A cue cards.

### Language Adaptation
Write in **any language** (English, Turkish, Spanish, German, etc.). The agent explains concepts in your chat language while keeping technical exam keywords and rapid-lookup triggers in your **course's official exam language**.

### Installation

**Option 1 — One-line install via `skills` CLI (after publishing to GitHub):**
```bash
npx skills add yarkintas/academic-study-tactics -g
```

**Option 2 — Manual copy (works immediately with a `.zip` or cloned folder):**
- **Global (all courses/projects):** copy `academic-study-tactics/` into `~/.agents/skills/`
- **Single course folder:** copy `academic-study-tactics/` into `<your-course-folder>/.agents/skills/`

### Ready-to-Use Prompts
- *"Using `academic-study-tactics`, build a 4-day countdown study plan and source map from the slides in this folder. My exam is closed-book and paper-only."*
- *"Teach me Chapter 3 interactively with analogies, full step-by-step traces, exam traps, and a short quiz after each subtopic."*
- *"Audit every formula in our slides against `formula_sheet.pdf` and create a last-hour sheet separating ON SHEET vs. NOT ON SHEET."*
- *"Build an open-book study guide with a 5-second keyword-to-page lookup index on page 1."*
- *"Here are messy group-chat recall notes (`notes.png`). Repair typos/incomplete items and patch every untouched syllabus topic."*
- *"Generate a 20-question trap-engineered mock exam where every wrong option comes from a realistic student mistake. Put full worked solutions at the bottom."*
- *"Prepare an oral-defense guide and bilingual tablet Q&A cards (spoken English + one-line native core logic) for my project."*

---

## Türkçe

### Bu Skill Ne İşe Yarar?
Standart AI yanıtları genellikle uzun, pasif özetler döker. **Academic Study Tactics**, yapay zekâyı aktif ve sınav odaklı bir çalışma koçuna çevirir: hocanın kendi kurallarını ve diyalektini sabitler, gerçek sınav tuzaklarını öne çıkarır, her alt konu sonunda interaktif sorular sorar ve sınav formatına (kapalı kitap, açık kitap, son saat, sözlü savunma) özel rehberler üretir.

### İçerik (6 Aşama · 22 Taktik)
1. **Hazırlık & Eksik Teşhisi** — Kaynak haritası, hoca konvansiyonu kilitleme, bozuk/eksik not onarımı + syllabus boşluk yamama, blok bazlı geri sayım planı.
2. **Konu Kavrama** — Önce sezgi ve günlük hayat benzetmesi, atlama yapmadan adım adım tam izleme (trace), 5 saniyelik karar haritaları & mekanik kısayollar, karşılaştırma matrisleri, görsel merdiven/şemalar.
3. **Tuzak Avcılığı & Hata Bağışıklığı** — `⚠️ Sınav Tuzağı` kutuları, sayısal karşı-örnekle çürütme, kişisel `🛡️ Sınav Salonu Altın Kontrol` hata kalkanı.
4. **Aktif Tekrar & Sınav Simülasyonu** — Sokratik mikro-test & görsel düzeltme döngüsü, gerçek hatalardan türetilmiş çeldiricili deneme sınavları, araçsız/süreli (kâğıt-kalem, autocomplete'siz) simülasyon.
5. **Sınav Formatına Özel Rehberler** — Resmi formül kağıdı denetimi (`🟢 Sheet'te VAR / 🔴 Sheet'te YOK`), açık kitap 5 saniyelik hızlı arama indeksi, son saat düşük yorgunluklu tekrar listesi.
6. **Sözlü Savunma & Sunum** — *"Neden böyle yaptık?"* tasarım sapma analizi, kişiye özel parametre/veri izlemesi, yüksek çarpanlı derin *"Neden?"* soruları, çift dilli tablet sunum kartları (akıcı İngilizce + tek cümlelik `TR Mantık`).

### Kurulum

**Yöntem 1 — GitHub üzerinden tek komut (yayınlandıktan sonra):**
```bash
npx skills add yarkintas/academic-study-tactics -g
```

**Yöntem 2 — Klasör / `.zip` ile doğrudan kurulum:**
- **Global (tüm derslerde):** `academic-study-tactics/` klasörünü `~/.agents/skills/` içine kopyala.
- **Tek bir ders klasöründe:** `academic-study-tactics/` klasörünü `<ders-klasorun>/.agents/skills/` içine kopyala.

### Örnek Komutlar
- *"Bu klasördeki slaytlarla 4 günlük blok çalışma planı ve kaynak haritası çıkar. Sınav kâğıt üstünde ve kapalı kitap."*
- *"Bölüm 4'ü önce günlük hayat benzetmesi, sonra adım adım tam izleme ve sınav tuzaklarıyla anlat; her alt konu sonunda bana soru sor."*
- *"Slaytlardaki formülleri resmi `formula_sheet.pdf` ile karşılaştır; `Sheet'te VAR` ve `Sheet'te YOK` diye ayırıp son saat özeti yap."*
- *"Açık kitap sınav için ilk sayfasında 5 saniyelik İngilizce anahtar kelime → sayfa indeksi olan bir rehber hazırla."*
- *"Arkadaş grubundan gelen şu yarım notları onar ve syllabus'ta olup notlarda hiç olmayan konuları sıfırdan tamamla."*
- *"Her yanlış şıkkı gerçek bir öğrenci hatasından hesaplanmış 20 soruluk deneme sınavı hazırla; çözümler en altta olsun."*
- *"Proje sözlü savunmam için 'Neden böyle yaptık?' rehberi ve çift dilli tablet kartları (sade İngilizce + TR Mantık) oluştur."*

---

## Repository Structure

```text
academic-study-tactics/
├── SKILL.md                           # Core principles, localization rules, 6 operational modes
├── README.md                          # Bilingual documentation & installation guide (EN / TR)
├── LICENSE                            # MIT License
└── references/
    ├── tactics-catalog.md             # Full 22-tactic catalog with cross-discipline examples
    └── deliverable-templates.md       # 7 ready-to-use Markdown study deliverable blueprints
```

## License
Released under the [MIT License](./LICENSE).
