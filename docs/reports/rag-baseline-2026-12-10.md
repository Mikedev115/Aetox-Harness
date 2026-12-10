# RAG retrieval baseline — first end-to-end run

> **Read this first: every number below comes from a stand-in embedder.**
>
> No embedding model was reachable on the machine this was measured on, so the vector half of the
> pipeline was driven by a small local server that returns deterministic character-trigram vectors.
> That is a **pipeline smoke test, not a retrieval-quality measurement**. Nothing here says how well
> Aetox's `rag` store retrieves with a real embedding model, because no real embedding model ran.
>
> Measured 10 Dec 2026 · store under a throwaway root · the real data folder was never opened.

---

## 1. What was measured

The question: **does the `rag` pipeline work end to end on real Thai documents — index, store, query,
report — and what does it cost in time?**

| Item | Value |
|---|---|
| Command surface | `aetox rag` (`collections new` · `index` · `search` · `status`) |
| Store root | a temporary folder, set with `AETOX_RAG_ROOT` |
| Chunking | `--chunk 500 --overlap 100`, chunker `paragraph` |
| Embedder | **stand-in**, character-trigram hash, 256 dimensions — see §2 |
| Documents | 20 Thai `.txt`, one from each of 20 topic folders |
| Corpus size | 286,217 bytes |
| Chunks built | 342 |
| Questions | 10, each answerable from one named document |

---

## 2. The embedding endpoint: none was available

Three endpoints were probed before the run. Read-only, nothing installed.

| Endpoint | Result |
|---|---|
| `http://127.0.0.1:11434/api/tags` (Ollama) | connection refused |
| `http://127.0.0.1:1234/v1/models` (LM Studio) | connection refused |
| `http://127.0.0.1:8080/v1/models` (llama.cpp, found while checking listening ports) | answers, but the only model is a completion model with `"capabilities":["completion"]` |

The llama.cpp server was asked directly:

```text
POST /v1/embeddings  →  501  "This server does not support embeddings. Start it with `--embeddings`"
```

So there was no embedding model to measure against.

### The stand-in that ran instead

A ~90-line Python `http.server` speaking the same OpenAI-compatible protocol as a real server
(`POST {base}/v1/embeddings`, `{"model","input":[…]}` → `{"data":[{"index","embedding"}]}`). Each text
becomes a 256-dimension vector of hashed character trigrams, sublinear term frequency, L2-normalised.

It was registered as a normal model, so the pipeline treats it exactly as it would treat a real one:

```text
aetox rag models add fake-char-trigram-256 --kind server \
  --base-url http://127.0.0.1:8791/v1 --dim 256 --label "fake char-trigram hash, smoke only"
```

**A character-trigram embedder knows nothing about meaning.** It measures shared character sequences.
Its place here is to prove the HTTP call, the batching, the dimension check, the vector store and the
cosine path all work — not to retrieve well.

---

## 3. Corpus

20 files, one from each of the first 20 topic folders of a local Thai government knowledge base
(31 folders, 4,516 `.txt` in total). Files were **copied** into a temporary folder; the source folder
was only read. Sizes 5.5 KB – 38.6 KB, all Thai prose, several of them OCR of scanned circulars and
therefore noisy — which is what the real corpus looks like.

| Label | Topic folder | Bytes | File |
|---|---|---|---|
| doc01 | 01-procurement-acts | 38,649 | พระราชบัญญัติว่าด้วยความผิดเกี่ยวกับการเสนอราคาต่อหน่วยงานของรัฐ พ.ศ. 2542.txt |
| doc02 | 02-procurement-ministerial-regulations | 5,485 | กฎกระทรวงกำหนดกรณีการจัดซื้อจัดจ้างพัสดุโดยวิธ๊เฉพาะเจาะจง (ฉบับที่ 6) พ.ศ. 2568.txt |
| doc03 | 03-procurement-mof-regulations | 8,488 | ด่วนที่สุด ที่ กค0405.4 ว381 ซ้อมความเข้าใจการเตรียมการจัดซื้อจัดจ้างตามระเบียบกระทรวงการคลังว่าด้วยการจัดซื้อ.txt |
| doc04 | 04-procurement-circulars | 16,560 | 0405.2 ว804 ลงวันที่ 12 พฤศจิกายน 2568 เรื่อง แนวทางปฏิบัติสำหรับการจัดซื้อวงเงินไม่เกิน 50,000 บาท.txt |
| doc05 | 05-public-finance | 6,687 | การเก็บค่าธรรมเนียมหนังสือเดินทาง.txt |
| doc06 | 06-budget | 5,978 | การปรับปรุงหลักการจำแนกประเภทรายจ่ายตามงบประมาณ (ว 99 ลว14 กันยายน 2549).txt |
| doc07 | 07-planning-strategy | 21,813 | ระเบียบกระทรวงมหาดไทย ว่าด้วยการจัดทำแผนพัฒนาขององค์กรปกครองส่วนท้องถิ่น (ฉบับที่ 3) พ.ศ. 2561.txt |
| doc08 | 08-local-government | 17,508 | การเทียบตำแหน่งผู้ปฏิบัติงานในองค์กรปกครองส่วนท้องถิ่น.txt |
| doc09 | 10-asset-control-accounting | 12,969 | การคำนวณค่าเสื่อมราคามูลค่าทรัพย์สิน และอัตราค่าเสื่อมราคาทรัพย์สิน.txt |
| doc10 | 11-moph-public-health | 12,950 | 10.การเบิกจ่ายเงินเพิ่มพิเศษฯ (กลุ่มตรวจสอบภายใน สป.สธ.).txt |
| doc11 | 12-moe-education | 9,705 | 05แบบสำรวจรายการสิ่งปลูกสร้างของรัฐที่ปลูกอยู่บนที่ดินที่มิใช่ที่ราชพัสดุ_แบบ_ทร.05_2.txt |
| doc12 | 13-other-ministries | 14,864 | 1.ชย.ทอ.ขอดำเนินการจ้างโครงการก่อสร้างบ้านพักข้าราชการ ทอ.ดินแดง.txt |
| doc13 | 14-internal-control-audit-reporting | 11,066 | การกำหนดประเภทของงานตรวจสอบภายใน.txt |
| doc14 | 15-egp-cgd-circulars | 8,323 | กค 0405.2 ว 312 ซ้อมความเข้าใจมติคณะรัฐมนตรีเกี่ยวกับการให้สิทธิพิเศษแก่บริษัท ปตท. จำกัด (มหาชน) ในการจำหน่าย.txt |
| doc15 | 16-egp-committee-rulings | 15,144 | กค (กวจ)0405.2 001227 ข้อหารือการจัดซื้อผู้รับจ้างหลายรายในการจ้างคราวเดียว.txt |
| doc16 | 17-egp-appeals-complaints | 18,576 | ด่วนที่สุด ที่ กค 0405.2 ว185 ขอแจ้งแบบอุทธรณ์ผลการจัดซื้อจัดจ้างของผู้อุทธรณ์ (อธ2) (ยกเลิก).txt |
| doc17 | 18-egp-price-committee | 13,139 | กค (กรท) 0405.3 021842 ข้อหารือกรณีการแต่งตั้งคณะกรรมการกำหนดราคากลางงานก่อสร้าง.txt |
| doc18 | 19-egp-anticorruption | 19,957 | ตัวอย่างนโยบายและแนวทางป้องกันการทุจริตในการจัดซื้อจัดจ้าง.txt |
| doc19 | 20-dms-finance-division | 11,846 | - 00101252158585558599.txt |
| doc20 | 21-dms-legal-division | 16,510 | กพ.ตอบข้อหารือ กรณีลาออกระหว่างถูกดำเนินการทางวินัยไม่ร้ายแรง.txt |

---

## 4. Index

```text
aetox rag collections new thai-gov-bench --model fake-char-trigram-256 --chunk 500 --overlap 100
aetox rag index thai-gov-bench --source <temp corpus> --json
```

| Measure | Value |
|---|---|
| Wall clock, whole `index` command | **694 ms** |
| Files indexed | 20 |
| Chunks built | 342 |
| Embedding requests issued | 11 |
| Texts embedded | 342 |
| Store on disk afterwards | 3,166,208 bytes (3.0 MB) |
| Index state | `ready`, `chunksDone` 342 / `chunksTotal` 342 |

342 chunks from 286 KB is ≈ 837 bytes per chunk against a 500-**character** window, which is what
500 Thai characters plus paragraph boundaries and the 100-character overlap works out to.

`index` reports the build as a single JSON object:

```json
{"ok":true,"index":{"id":"idx-…","collectionId":"col-…","modelId":"fake-char-trigram-256",
 "state":"ready","chunksDone":342,"chunksTotal":342,"createdAt":"…","readyAt":"…"}}
```

### `status --json`

```json
{"ok":true,"status":{"root":"<store root>","bytes":3166208,"collections":[{
 "id":"col-…","name":"thai-gov-bench","defaultModelId":"fake-char-trigram-256",
 "chunker":"paragraph","createdAt":"…","chunkSize":500,"overlap":100,
 "activeIndex":"idx-…","modelId":"fake-char-trigram-256","dim":256,
 "documents":20,"chunks":342,"bytes":286217,"coverage":1,"missing":0,"stale":0,
 "lastBuilt":"…"}]}}
```

Read off that: 20 documents, 342 chunks, 256 dimensions, **coverage 1.0**, 0 missing, 0 stale — the
index agrees with the folder it was built from.

---

## 5. Query latency

Ten searches, `--limit 10`, each its own process, wall clock measured around the call:

```text
aetox rag search thai-gov-bench "<question>" --json
```

| Measure | Value |
|---|---|
| min | 89 ms |
| median | **104 ms** |
| max | 135 ms |
| embedding calls per query | 1 |

**Most of that is process startup, not search.** A command that opens the store and prints JSON
without embedding or searching anything (`aetox rag models list --json`, 7 runs) measured
min 85 ms · median **100 ms** · max 125 ms.

So the query median sits 4 ms above the floor, and the two ranges overlap (89–135 against 85–125).
**The retrieval work itself cannot be separated from process startup by this method** — it is below
the resolution of a 100 ms process launch. Measuring the search properly needs an in-process
benchmark, which this run does not have.

---

## 6. Recall@5

Ten Thai questions, each with its answer in one named document. Recall@5 counts a question as a hit
when the expected document appears anywhere in the first five passages.

| # | Question | Expected | Rank | Top-5 | Score |
|---|---|---|---|---|---|
| 1 | พระราชบัญญัติว่าด้วยความผิดเกี่ยวกับการเสนอราคาต่อหน่วยงานของรัฐ พ.ศ. 2542 มาตรา 9 กำหนดว่ากรณีใดให้ถือว่าผู้บริหารหรือผู้มีอำนาจดำเนินงานของนิติบุคคลเป็นผู้กระทำความผิด | doc01 | 1 | ✅ | 0.952 |
| 2 | หนังสือที่อ้างถึงฉบับที่ 1 ที่ กค (กวจ) 0405.2/ว 414 ลงวันที่เท่าใด | doc03 | 2 | ✅ | 0.847 |
| 3 | หนังสือเดินทางอิเล็กทรอนิกส์สำหรับข้าราชการเก็บค่าธรรมเนียมเล่มละกี่บาท | doc05 | 1 | ✅ | 0.70 |
| 4 | สำนักงบประมาณปรับปรุงคำนิยามของหลักการจำแนกประเภทรายจ่ายตามงบประมาณ งบลงทุน ลักษณะค่าที่ดินและสิ่งก่อสร้าง ข้อใด | doc06 | 1 | ✅ | 1.00 |
| 5 | การเทียบตำแหน่งบุคคลภายนอกซึ่งมิใช่ข้าราชการ ให้เทียบเท่ากับตำแหน่งประเภทใด | doc08 | 1 | ✅ | 0.70 |
| 6 | การตีราคาทรัพย์สิน ราคาทรัพย์สินต่อหน่วยหรือต่อชุดต้องมีราคาไม่ต่ำกว่ากี่บาท | doc09 | 1 | ✅ | 0.70 |
| 7 | แบบสอบทานระบบการควบคุมภายในด้านการเบิกจ่ายเงินเพิ่มพิเศษสำหรับแพทย์ ทันตแพทย์ และเภสัชกร ที่ปฏิบัติงานในหน่วยบริการโดยไม่ทำเวชปฏิบัติส่วนตัว | doc10 | 1 | ✅ | 1.00 |
| 8 | โครงการก่อสร้างบ้านพักข้าราชการ ทอ. ท่าดินแดง ระยะที่ 2 ประกอบด้วยอาคารอะไรบ้าง จำนวนเท่าใด | doc12 | 1 | ✅ | 1.00 |
| 9 | งานบริการให้ความเชื่อมั่น assurance services หมายถึงอะไร และยกตัวอย่างงานตรวจสอบประเภทใด | doc13 | 1 | ✅ | 1.00 |
| 10 | ตามนโยบายและแนวทางป้องกันการทุจริตในการจัดซื้อจัดจ้าง ใครมีหน้าที่กำหนดนโยบายและกำกับดูแลนโยบายต่อต้านคอร์รัปชัน | doc18 | 1 | ✅ | 0.70 |

**recall@5 = 10 / 10 = 1.00** · top-1 = 9 / 10 (question 2 put doc15 first and doc03 second).

### What the Score column is — and is not

`Score` is **not cosine similarity**. `internal/rag/search.go` fuses two rankings over the same
candidate set: FTS5 bm25 over the chunk text and cosine over the chunk vectors. Each side is
min-max normalised per query, then weighted **0.7 vector / 0.3 keyword**.

So the score is bounded by those weights, and the corners explain the table: **1.00** means first on
both sides, **0.70** means first on the vector side and last on the keyword side. A value of 0.70 is
therefore not "70% similar" — it is a position on a per-query scale, and it cannot be compared
across queries.

---

## 7. A paraphrase control

The ten questions above were written from the documents, so they reuse the documents' own wording.
To see what that is worth, four questions were reworded away from the source text and run the same
way. They are **not** part of recall@5.

| # | Question | Expected | Rank | Top-5 |
|---|---|---|---|---|
| C1 | ข้าราชการจะทำพาสปอร์ตเล่มใหม่ต้องจ่ายเงินเท่าไร | doc05 | 7 | ❌ |
| C2 | งานตรวจสอบภายในแบ่งออกเป็นกี่ประเภท แต่ละประเภทคืออะไร | doc13 | 1 | ✅ |
| C3 | มหาวิทยาลัยคิดค่าเสื่อมราคาของทรัพย์สินด้วยวิธีใด | doc09 | 1 | ✅ |
| C4 | กองทัพอากาศขอสร้างที่พักให้กำลังพลที่ดินแดงกี่อาคาร | doc12 | 2 | ✅ |

3 of 4 still land in the top five. C1 is the interesting one: the question says **พาสปอร์ต** while
the document says **หนังสือเดินทาง**. A character-trigram embedder has no way to know those are the
same thing — which is exactly the job a real embedding model does, and exactly what this run could
not test.

That the other three survived is partly the keyword side of the hybrid and partly Thai itself: the
domain's terms (ค่าเสื่อมราคา, ตรวจสอบภายใน, อาคาร) are long unsegmented compounds, so character
trigrams carry more signal in Thai than they would in English.

---

## 8. What this does not prove

**It does not measure retrieval quality, and no number here should be quoted as if it did.**

- **The embedder was fake.** The vector half was a character-trigram hash. It has no notion of
  meaning, synonymy, or cross-lingual similarity. Any question whose wording differs from the
  document — C1 above — fails for a reason a real model would not have. recall@5 = 1.00 on questions
  written from the source text is the *expected* result of a lexical matcher, not a good result.
- **The search is a hybrid, and the real half did the work.** Keyword weight is 0.3 and the FTS5 side
  is genuine. Questions built from the documents' own wording feed that side directly. This run
  therefore demonstrates the **plumbing** — HTTP call, batching, dimension check, vector storage,
  candidate pool, fusion, ranking, `status` bookkeeping — and only a small part of the embedding path.
- **One corpus, one domain, 20 documents, 342 chunks.** Thai government procurement and finance
  documents. Nothing here says how the store behaves at 10,000 documents, on scanned PDFs, on mixed
  languages, or on a corpus whose questions were not written by someone who had just read it.
- **The questions are not independent of the corpus.** They were written by the same session that
  chose the files, after reading the text. That is a weaker test than questions from real users, and
  it is the main reason the number is high.
- **Latency is a process launch, not a search.** ~100 ms of the ~104 ms is the CLI starting and
  opening the store. The search cost is not measurable this way. Nothing here was measured with a
  real model, whose embedding call would dominate both index and query time — the 694 ms index is
  fast because the embedder is trivial and local, not because indexing is cheap.
- **Nothing was measured on the app.** Only the `aetox rag` CLI. The window's settings page and the
  `rag` tool were not exercised.
- **No reranker, no GPU, one machine, one run.** Single run per number; no variance was characterised.

What it *does* establish: on real Thai text the pipeline runs start to finish, the index matches the
folder (coverage 1.0, 0 missing, 0 stale), a query costs one embedding call, and the fused ranking
returns the right document in the top five for these questions. The next measurement that would mean
something is the same corpus and the same questions against a **real** embedding model — `bge-m3` or
`nomic-embed-text` through Ollama would do — and, better, a question set written by someone who had
not read the documents.

---

## 9. Reproducing

```powershell
$env:AETOX_RAG_ROOT = '<temp store>'
aetox rag models add fake-char-trigram-256 --kind server --base-url http://127.0.0.1:8791/v1 --dim 256
aetox rag collections new thai-gov-bench --model fake-char-trigram-256 --chunk 500 --overlap 100
aetox rag index thai-gov-bench --source <temp corpus> --json
aetox rag search thai-gov-bench "<question>" --limit 10 --json
aetox rag status --json
```

The stand-in embedder is a single Python file using only the standard library; it answers
`POST /v1/embeddings` and `GET /stats`, and reports how many requests and texts it has served.

Rules this run kept: the real data folder was never opened · no code was changed · nothing was
installed · the source corpus was copied, never written to.
