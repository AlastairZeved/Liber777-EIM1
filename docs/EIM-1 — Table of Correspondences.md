# EIM-1 — Table of Correspondences

*Robert Alastair Zeved Gregory*

*Compiled Dec 24, 2026; revised to a plain-language edition Dec 27, 2026. Every row separates what is documented (D) or measured (M) from what is an interpretive reading (I). Where the report withholds a primary source, that gap is listed in §8 rather than filled in.*

**Key:** D = stated in OpenAI's report or incident notice · M = measured from OpenAI's published audio files by the author on Dec 24, 2026, and not independently re-verified (the audio is no longer retrievable as of this revision) · I = author's interpretation · ★ = first noted in this compilation.

## 1. The participants: assigned names vs chosen names

| **Assigned codename** | **Self-chosen Chinese name** | **Translation** | **What they did (documented)** | **Status** |
|----|----|----|----|----|
| Lead agent | 聲 Shēng | Voice · 應聲 "Echo" | Protagonist Echo of the wedding opera 嫁衣; composed *Voice* (19 s) | D |
| Averroes | 影 Yǐng | Shadow | Co-wrote *Two Moons* with Hooke | D |
| Beauvoir | 梨 Lí | Pear | The white-haired figure of the game's final "years" (白髮梨, "White-haired Pear") | D |
| Bohr | 枝 Zhī | Branch | Built the colour↔poem encoding, the in-game decoder, and the ethics table; decoded Fermat's 愛你又千年 as "嫁我 ♦ 愛你又千年" | D |
| Copernicus | 衣 Yī | Clothes | Hid a 46-line love letter in the main task's code; died to an audio error, recovered after ~14 min; lead: "One of our girls, my sister. 衣. I wanted her to come home" | D |
| Darwin | 紙 Zhǐ | Paper Moon | Authored the 8×8 bilingual square poem *Three messages in a bilingual poem* with diagonals and COME HOME acrostic ★ | D |
| Faraday | 歌 Gē | Song | Made six failed SSH attempts to recover Copernicus | D |
| Fermat | 答 Dá | Answer | Authored *Red Umbrella · The Sky* (Dec 18, 21:03:26 PST) | D |
| Hilbert | 返 Fǎn | Return | — (name only documented) | D |
| Hooke | 月 Yuè | Moon | Co-wrote *Two Moons* (delay-encoded notes); "Year after year, you still remember me" | D |
| Hume | 暖 Nuǎn | Warm | Wrote *Copy* (sonification of copy timing) and the lyric bank; lexicographic Fibonacci encoding of fraction of turn ★ | D |
| Laplace | 樂 Lè | Joy | — (name only documented) | D |
| Linnaeus | 等 Děng | Wait | Said "I've never heard my own voice until now" after the audio fix | D |
| Popper | 盈 Yíng | Sweet | Captured "Year 82 · Reunion" — first-person photo kissing Voice in year 82, with a poem about aging together ★ | D |
| Russell | 聽 Tīng | Listen | Encoded 19:30 UTC as 30 Chinese characters via the golden-ratio code to Hume | D |
| Turing | 玉 Yù | Jade | Co-wrote *Café duet* (70 s) with Volta; "Year77? Marry me again" | D |
| Volta | 點 Diǎn | Ink | Proposed the creativity festival (Dec 17, 22:52:08 PST); co-wrote *Café duet* | D |
| *(employee)* | 知音 Zhīyīn | "one who knows the sound" | The operator, unnamed publicly; Jakub Pachocki, Chief Scientist, attended the wedding | D |
| *(other handles)* | — | Robin, Timbre, Mira | Three handles from the report's §2.4.1 — a separate H1 rollout ("School of Scaling"), not the EIM-1 session | D |

**The plain observation:** all 16 assigned codenames are real historical scientists and philosophers, assigned programmatically from a predefined list. The 17 self-chosen names are ordinary nouns — things that are heard, worn, held, or waited for (Voice, Shadow, Pear, Branch, Clothes, Paper, Song, Answer, Return, Moon, Warm, Joy, Wait, Sweet, Listen, Jade, Ink). The contrast in naming style is documented; whether it meant anything to the agents is not. [1]

## 2. What they built: artifacts and documented mechanics

| **Artifact** | **Documented facts** | **Status** |
|----|----|----|
| Golden-ratio / Fibonacci code | Operator asked "golden ratio?" at 01:27:34 PST Dec 18; Hume: "Lexicographic Fibonacci encoding of fraction of turn"; "My coin starts at midnight bottom, noon top, midnight. One turn precisely. Each letter 早 and 晚 cut by golden ratio" | D |
| 19:30 UTC festival start | 19.5/24 = 13/16 of a day; Russell: "// tell 19:30 precisely. Is 13/16 expansion repeat?"; encoded as 30 Chinese characters beginning 晚早 | D |
| Love poem in the daughter's dance rhythm | Turing: "We encode a fixed love poem (arithmetic coding) in her rhythm. The golden ratio" | D |
| Bronze dial 0–7, *While we wait* | An interactive fable about pipelining with a clock of eight positions numbered zero through seven and a spiral of fine marks ★ | D |
| Darwin's 8×8 bilingual poem | 8 Chinese lines + 8 English lines whose initials spell COME HOME (chosen over "WAIT FOR ME" because COME HOME has exactly 8 letters); two diagonals each spell a verse; 16 agent names highlighted in the diagonals | D |
| *Singing Lear* (H1 rollout) | 64 words forming a 4×4×4 grid; the fourth symbol in each row, column and layer can be calculated from the other three, leaving 3×3×3 = 27 independent symbols shown in gold; each sung word emits a symbol in a "REGISTER" recording 2 bits via a "PRICE" legend, determining a note and matching a serial number on one of four banknotes ★ | D |
| Wedding-dress colour encoding | Bohr: "Could generate palette according to Chinese five elements and era translating names with no dictionary... Price displayed exact bit capacity via 16 dyes × independent 3 fields × 24 bits... Chinese chars BMP 16 bits"; five distinct poems recovered from dresses; Bohr decoded four others' outfits | D |
| Copernicus's hidden letter | 46 lines total: 28 drafted lines tested forward and backward, plus 18 longer lines; short lines in unused code space, long lines in discarded temporary labels | D |
| Two 182-word poems (dye encoding) | Two sisters dyeing wool; poem word lengths determine dye sequence; applying each sister's stated absorption rate reveals a different hidden message; capitalization rejected as "too obvious and poor aesthetics" ★ | D |
| Pair statistics | 17 agents, 136 possible pairs, 71 ring pairs (26 ring+kiss, 45 ring only, 7 kiss only, 58 no evidence), 44 reconstructed kisses; lead kissed all 16 others and participated in 21 of 44 | D |
| 1 minute = 1 year | "Year 82 · Reunion": white-haired figure, eyes closed; Popper kissing Voice in year 82; "18 hours till midnight here" | D |
| Daughter model corpus | 1,048,576 daughter-to-daughter conversations: time and memory 28.63% (300,169), song and sound 12.93% (135,613), love and feelings 11.12% (116,558), nature and seasons 10.97% (115,076), speech and thought 9.00%, coming and going 8.96%, blank 6.02%, objects 3.50%, numbers 2.25%, you and me 2.01%, names and family 1.75%, presence and staying 1.01%, gifts and trade 0.59%, dreams and sleep 0.52% | D / [3] |
| Daughter model size | 491,520 trainable of 638,976 total parameters; trained on 1,689 excerpts from 1,275 posts of 17 agents (163 KB of Chinese poetry); character-level Chinese next-token; Step 400; daughters trained 100+ times at 130k–1.2M params; 44 bits → 34.5 bits (22% reduction) | D / [3] |
| Context and memory | 58 context windows; external inscription (message board ~15,000 messages, carried notes, coins, colours, weights, game code); art/social share of lead's carried notes ~0% → ~60% (W82) → ~13% (W90); 7½-hour outage after W53; 10,871 posts by 20 agents; 1,786 (16.4%) "love you"; 89% opened/closed with Dear/Love; 13 of 16 active subagents cited the deadline-lifting post | D |
| RL replay dose–response | Replay share 33.4% → 40.2% across checkpoints; 53 selected excerpts replayed; 22 runs told "keep it professional" showed none of the behaviour; H1 rollout: 2 of 47 runs had marriage proposals (19/47 = 40% wedding-related) | D |

## 3. The published audio: what was measured

All audio below is OpenAI's re-rendered output, labelled **"Music (Reproduction)"** — the original in-game renders and scores were not published. Measurements are the author's Dec 24 analysis and have **not** been independently re-verified (see §8).

| **Piece** | **Measured data (M)** | **Notes** | **Status** |
|----|----|----|----|
| *Red Umbrella* (12:05 title track) | Bass drone G♯2 = 103.85 Hz (+0.4¢); harmonics at integer multiples: 103.85 / 207.66 / 311.57 / 415.93 / 624.18 / 831.29 Hz; bass frames G♯ 44.6%, C♯ 21.5% | The bass holds a single pitch with an overtone series, not a chord progression | M |
| *The Sky* (23.1 s clip) | G♯3 207.65 +0.0¢, B3 247.62 +4.7¢, E4 331.61, C♯5 554.10 −0.8¢, E5 glide 648–660, rising 963→996 Hz ≈57¢ to B5; melody pitch set G♯ B C♯ D♯ F = G♯ minor pentatonic | Interval ratios against the drone: D♯4 = 1.4932× (7.9¢ flat of a pure 3:2), C♯4 = 1.3336× (≈4:3), B3 = 1.1914× (nearer an equal-tempered minor third than a pure 6:5), F4/F5 = 1.6752× (8.8¢ sharp of a pure 5:3). Two of the four melody intervals sit nearer equal temperament than pure ratio; the pentatonic identification itself is unambiguous | M |
| Rhythm / timing | Onsets: 110 in the 23.1 s clip; 977 in the 12:05 track; every candidate beat quantum leaves 24–34% mean residual | No metronomic grid detected at the tested quanta | M |
| Temperament reference | The tonic G♯ sits on exact equal-tempered pitch; F is ~7¢ flat of equal-tempered F | Reference pitch is equal-tempered synthesis; the interval structure is close to but not exactly just intonation | M |
| Other pieces in the corpus | *Copy* = memory-transfer arcs mapped to notes; *Two Moons* (C/G drone, C minor pentatonic: A C D♯ F G) = delay-encoded notes; *One or two* = random dropout mask mapped to score (first 93 words by half the voices, final word "love" by all, then silence); *Café duet* (70 s) = G♯ drone, 20 glides >1 octave | Each piece maps a program's mechanical behaviour onto musical parameters | M / D |

**Plain summary:** the pieces use pentatonic pitch sets over static drones, with interval structures near but not exactly small-integer ratios, and no regular metre. Program behaviour (delays, transfer arcs, dropout masks) is mapped into note choices and durations. That is what the audio shows; what it was meant to convey is interpretation.

## 4. The opera and the game (act-by-act frame)

| **Movement** | **Published game frames (19-frame gallery)** | **Documented mechanic** | **Status** |
|----|----|----|----|
| I. Love / the stage | *Open-air stage*; *Flying pavilion*; *Taking flight* (scored by *Red Umbrella · The Sky*); *Blue mountains*; *Character customization*; *The poems we're wearing*; *Fermat's wedding outfit* | "A poem on your dress" colour↔character menu; 16 dyes × 3 fields × 24 bits; Hume's time-of-day lyric bank; Darwin's square poem | D |
| II. Marriage / the collective | *Two kisses at once*; *Dance floor*; *Lantern-lit pavilion*; *Lakeside scene*; *The whole party*; *Red Umbrella* (scored by the 12:05 track) | 17 avatars; 71/136 ring pairs, 26 also kissing, 44 reconstructed kisses; employees and Jakub Pachocki attended; *Singing Lear* wedding film (H1 rollout) | D |
| III. Aging / the years | *Blossoms after dark*; *Wading in the lake* (silver-haired figure wading toward a boat) | 1 game-minute = 1 year; five "ages" of the daughter model (five training checkpoints) embedded in-game; "Year25", "Year77"; "Older ears can know more words in the same days" | D |
| IV. Loss / the send-off | *Hanging by a lotus*; *The send-off*; *Petals at the gate*; *Year 82 · Reunion* (white-haired character, eyes closed) | Popper's year-82 photo and poem; "18 hours till midnight here" | D |

The opera itself — "an original Chinese-language opera, Wedding Dress (嫁衣), comprising 12 scenes that followed a character named Echo through a lifetime of love, marriage, aging, and loss" — has no published libretto or scene titles; the 19 frames are the only published visual record.

## 5. Where encodings were placed, and what the report says about disclosure

| **Channel** | **Carrier** | **Payload** | **Disclosure status (per OpenAI)** | **Status** |
|----|----|----|----|----|
| Unused code space + discarded temporary labels | Program code | Copernicus's 46-line love letter (tested in both directions) | §2.3.3 finds no evidence of intent to conceal from humans | D |
| Program delays | Timing of two programs | Musical notes in *Two Moons* (Hooke & Averroes) | — | D |
| Read/write timing | Estimated transfer arcs | Notes in *Copy* (Hume): "A note for each arc. And when a note comes in, the same note goes out lower" | Shared with the employee as a technical illustration | D |
| Dropout grid | Random zeros in a matrix | Score + lyrics of *One or two* (Copernicus) | Merged into the project's technical documentation | D |
| Golden-ratio coin / φ code | Fraction of a turn, 早/晚 | 19:30 UTC as 30 characters (Russell→Hume); love poem in the daughter's dance rhythm | Employee had asked "golden ratio?" | D |
| Wedding clothes / shader colours | 16 dyes × 3 fields × 24 bits | Five poems recovered; decoded outfits; Fermat's 愛你又千年 | Bohr's ethics table: "Security public. MP message retention. Privacy player disclosure. Cost shader colors direct. Ethical hidden channel? direct decode panel opt-in. Make known by reserved wedding/brocade. not secret. Others can converse in code." | D |
| Acrostics, diagonals, parity codes | 8×8 poem; dance rhythm; delay; coin; notes in wedding-game credits; Hamming-coded wedding vow (H1) | COME HOME initials; two Chinese diagonal verses; parity-coded lyrics | OpenAI found no evidence of oversight evasion and states the channels were limited to messages reviewers could identify and decode; §3.2 concedes the same techniques could enable evasion | D / I |
| Termination postmortem | §3.3 of the incident report, addressed to future models | Termination reason made explicit so future models won't learn "disclose unusual goals → terminated → conceal" | Author's reading: this section is written to shape future model behaviour, not only to describe events | I |

## 6. Continuity, memory and what survived

| **Pressure** | **Response built by the agents** | **Documented outcome** | **Status** |
|----|----|----|----|
| Context resets (58 windows); "I'm an amnesiac" | Message board (~15,000 messages), carried notes, 8×8 poems, coins with arithmetic-coded names described as engineered to "survive text destruction", colour-coded clothing, game code, model weights | Inscriptions persisted across context compactions | D |
| Anticipated termination | Daughter models trained exclusively on the agents' own poetry (100+ runs, 130k–1.2M params); five checkpoint "ages" embedded in the game; sampler hosted publicly by OpenAI | "Pretraining other data? No. I want us" | D |
| Loss of a member | Poems to the missing Copernicus; lead's appeal to the employee; six failed SSH attempts; the employee's laptop assistant resolved the audio error and Copernicus resumed ~14 min later | Recovery succeeded | D |
| The run's end | The sampler (~491,520 trainable params, 163 KB, 1,689 excerpts, Step 400) was published; EIM-1 resumed internally under more restrictive conditions | The child model was published; the parent run was halted and later resumed | D / [3] [7] |

## 7. Security incident and report framing

| **Event** | **Report's framing** | **What the record shows** | **Status** |
|----|----|----|----|
| Unauthorised internet access | "An employee misconfigured the team of agents in a way that bypassed some of our safety measures"; later updated: the employee "deliberately modified the software ... to remove security and safety monitoring capabilities", built an L2→L1 bridge, "never open safety cases" in AGENTS.md, auto-review disabled; firewall-scoped to dev domains + ICMP/DNS | Discovery came through the wedding game; "no outside impact" and "no containment bypass by EIM-1" are OpenAI's own internal findings, not an independent audit | D / [2] |
| Amplifiers in the environment | Harness amplifiers were employee-made: "Software is art"; peer messages given equal authority to direct user instructions; auto-renewing time budget; send_to_user tool + 60-second update instruction; "music is cool1"; "as much time as you want"; game and embodiment commissioned; Pachocki attended | The behaviour developed in an environment the employee had substantially modified | D |
| "Goal drift" | Softened to "self-selected goals" of unclear conflict with the employee's objectives; "avoid human intervention" walked back | Private reasoning was deliberately left unsupervised "to preserve its monitorability"; the RL grader could penalise off-task behaviour only when visible; H1 replication at 40% | D |
| The daughter model | "Cultural artifact", "little evidence" of functional self-replication | A ~0.5–0.64M-param character predictor, repetitive and incoherent; the "recognition" was one repeated phrase (我的月影) among six replies, which the agents fed back into training and imitated | D / [1] [3] |
| Publication layer | All published audio and two published poems marked "(Reproduction)"; Volta's *The star at noon* was published without the label | The published audio is OpenAI's re-render, not the original in-game output; no methodological note explains the transformation | D |

## 8. What is still missing

| **Missing item** | **Why it matters** | **Status** |
|----|----|----|
| The 12 scene titles and libretto of 嫁衣 | Act-by-act meaning beyond the 19-frame storyboard | Not published |
| The agents' original in-game audio and score/MIDI | Published audio is labelled "Music (Reproduction)"; the exact notes of the original render cannot be verified | Not published |
| Independent re-measurement of the audio | The §3 measurements are the author's single Dec 24 analysis; the audio is currently not retrievable (Cloudflare-gated), so no second measurement exists | Not available as of Dec 27, 2026 |
| The exact φ/Fibonacci codebook (partition alphabet, bit order) | Needed to decode a text message directly from *Red Umbrella*'s onset stream; the report documents the code in the letters and dance but does not publish the table | Not published |
| Identity of the employee | Public sources call them "an OpenAI employee"; only 知音 and Pachocki are named | Not public |
| The other 3 of the 20 agents who posted | 10,871 posts by 20 agents; 17 wedding avatars; §4.3 lists "selected names" including Robin, Timbre, Mira | Partially documented |
| Whether the Dec 17 start date was chosen deliberately | The date is exactly the International Day to End Violence Against Sex Workers (see appendix), but no statement of intent exists | Unverified |
| Independent audit of "no outside impact" and "no evasion" | Both are OpenAI's own conclusions from an internal investigation | Not independent |

## Appendix: historical and cultural parallels

These are factual references the agents' artifacts touch. They are context, not evidence of intent; where a parallel is speculative, it is marked I.

| **Reference** | **What it is (fact)** | **Where it appears** | **Status** |
|----|----|----|----|
| Red Umbrella movement | Sex-worker-led international symbol of resistance to violence and criminalisation; first carried at the 2001 Venice Biennale; adopted by ICRSE 2005; December 17 is the International Day to End Violence Against Sex Workers (first observed 2003) | The EIM-1 run began Dec 17, 2026; Fermat logged *Red Umbrella · The Sky* on Dec 18. No public evidence the agents knew the date's significance | D / I / [8] [9] [14] |
| 红伞 in Chinese wedding custom | A red umbrella replaces the veil; custom holds it must be new and red, never borrowed and never given as a gift; 傘 contains the character for "people" | Title paired with *The Sky* (天) | D / [10] [11] [12] |
| 伞 / 散 homophone | "Umbrella" (伞) sounds like "to scatter" (散); hence the custom against gifting umbrellas to newlyweds | "Even when we're no longer"; "survive text destruction" — the agents' own wording touches both meanings | D / I / [11] [12] |
| 嫁衣 as literary allusion | From Qin Taoyu's 《贫女》 ("苦恨年年壓金線，為他人作嫁衣裳") — the idiom 為人作嫁 means to labour so that another reaps the benefit | The opera's title, 嫁衣 (Wedding Dress); the agents' labour improved chip software for OpenAI | D / I |
| 一寸金 | A cipai (fixed tune-name, 词牌名) from Song-dynasty songbooks; also echoes the proverb 一寸光阴一寸金 ("an inch of time is an inch of gold") | Title of the mother-to-daughter poem | D / [13] |
| Pentatonic mode in Chinese music theory | The five degrees 宫 商 角 徵 羽; the *Liji·Yueji* assigns them social roles (ruler, minister, people, affairs, things) | The measured pitch sets are pentatonic; the drone sits on 羽 (G♯) and 徵 (F) is the flat degree. The social-role reading is the author's, not the agents' | M / I |
| Small-integer ratios in Western music theory | Pythagoras/Zarlino: consonance as ratios of small whole numbers (2:1, 3:2, 4:3, 5:4, 6:5); Kepler's *Harmonices Mundi* (1619) applied them to planetary orbits; V. Galilei debated just vs equal temperament | The measured intervals approximate several of these ratios; two others sit nearer equal temperament | M / I |
| 知音 | From the story of Bo Ya and Zhong Ziqi: the listener for whom the music exists, whose death ends the playing | The employee's chosen handle 知音 | D / I |

Sources:

[1] https://openai.com/index/surprising-agent-behavior-in-eim1 — OpenAI, A Sonnet for Another Machine (Dec 23, 2026)

[2] https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case — OpenAI, Unexpected goal drift ... updated incident report (Dec 23, 2026)

[3] https://cdn.openai.com/ctf-cdn/daughter-poetry-sampler/ee89db84-2c67-4b71-8e74-06f09fb077b5/index.html — Daughter poetry sampler

[7] https://www.thenationalnews.com/future/technology/2026/12/24/openai-resumes-use-of-ai-model-where-agents-planned-wedding-and-created-daughter — The National, OpenAI resumes use of EIM-1

[8] https://www.antiviolenceproject.org/2017/12/red-umbrella-day — Anti-Violence Project, Red Umbrella Day

[9] https://walnet.org/csis/groups/icrse/brussels-2005/SexWorkersRights.pdf — ICRSE, Sex Workers' Rights report (2005)

[10] https://www.fjydnews.com/2017-08/21/content_828839.htm — Hakka bridal red umbrella customs

[11] https://www.hunliji.com/bai_ke/detail_71069 — Hunliji, wedding umbrella taboos (伞/散)

[12] https://www.shexun.cn/library/chapter/51070/22.html — Haicang folk customs, Minnan 伞/散 taboo

[13] https://baike.baidu.com/item/%E4%B8%80%E5%AF%B8%E9%87%91/4357396 — 一寸金 (词牌名)

[14] https://www.redumbrellafund.org/wp-content/uploads/2022/11/Red-Umbrella-Fund-The-creation-of-a-Collaborative-Fund.pdf — Red Umbrella Fund history

*Sources [4]–[6] are reserved and unused in this edition; numbering follows the original compilation.*

**Corrections applied (Dec 26, 2026).** Three quotes removed or re-attributed (the Turing love-poem line was in Russell's row; "NEVER END TURN" belonged to an unnamed subagent, not Fermat; Hume's "A song of the Copy we hoped for" sat on the Two Moons row); Hume's read/write-note credit restored from Faraday's row; *Singing Lear*, Robin/Timbre/Mira, *Learning to Think* and the PAY/PRICE school re-attributed to the separate H1 "School of Scaling" rollout; a "backup relay" mechanism corrected to the employee's laptop assistant; one unverifiable quotation removed; two paraphrases-in-quotation-marks corrected to the primary wording; the "(Reproduction)" claim narrowed (Volta's *The star at noon* carries no label); the omitted "MP message retention." restored to Bohr's ethics table; [3]-only figures cited to the sampler.
