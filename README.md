# HAN 한 — Korean Civilization Engine

**Explore Korean history through the people, places, texts, and objects that shaped it.**

How did a royal project become part of everyday written language? What can a collection of carved woodblocks tell us about the society that produced it? HAN helps readers turn questions like these into historical investigations.

Start with a period, choose a subject, and use **Ask HAN** to identify what to look for in the historical record. Korean names appear alongside English labels so you can carry the original terms into a catalog, archive, or scholarly search.

[Explore the site](#explore-the-site) · [Try an investigation](#try-an-investigation) · [Understand Ask HAN](#how-ask-han-works) · [Find sources](#where-to-look-for-evidence) · [Inside the project](#inside-the-project)

## Explore the site

| Page | What you can do |
| --- | --- |
| **Home** | Scan the **Historical canvas** for an overview of each period. Browse **Featured entities** for a person, place, text, or artifact to investigate. |
| **Explore** | Select a subject to fill in a suggested question, edit it, or write your own. Choose **Investigate** to request a research note. |
| **Timeline** | Compare five broad periods in chronological order using date ranges, Korean names, and short historical summaries. |
| **Sources** | Identify institutions whose collections or reference works may help you check a claim. |

The home page’s **Enter the civilization graph** button opens the Civilization Explorer. In this research prototype, you explore connections by selecting subjects and asking questions. The interface does not yet display an interactive network.

## Try an investigation

### King Sejong, Hunminjeongeum, and literacy

A document can tell us what its authors intended. Establishing how people used a writing system calls for other evidence. Here is one way to explore that distinction in HAN.

1. Open **Timeline** and find **Joseon (조선)**. Read the overview for context on government and scholarship.
2. Go to **Explore** and select **Hunminjeongeum (훈민정음)**. The suggested question appears in the text box. You can revise it before sending.
3. Replace the suggestion with the question below and select **Investigate**.

   > What does the preface to Hunminjeongeum say about why the new script was created? What evidence would help us determine who actually used it during the fifteenth century? Separate the two questions and flag any uncertainty.

4. Read the **Research note** and pick one claim to check. For a claim about the preface, look for an edition or translation of the text. For a claim about everyday use, look for dated examples of writing and scholarship about their authors and readers.
5. Visit **Sources** to choose an institution to search independently. Record the edition, passage, or catalog entry you consulted so another reader can follow your reasoning.

### Other questions to try

| Featured subject | Research question |
| --- | --- |
| **King Sejong · 세종** | How do historians distinguish Sejong’s personal contribution from the work of court scholars? Which records might help? |
| **Gyeongbokgung · 경복궁** | What could a palace plan reveal about royal authority in Joseon? What would we need written accounts to explain? |
| **Tripitaka Koreana · 팔만대장경** | What can the woodblocks themselves tell us about production in Goryeo, and what questions require written records? |

## Historical coverage

The current timeline offers five starting points. Its date ranges follow HAN’s introductory groupings. Some overlap, particularly during the transition from Silla to Goryeo.

| Period | Korean name | Dates shown | Themes |
| --- | --- | --- | --- |
| Three Kingdoms | 삼국시대 | c. 57 BCE–668 CE | Political competition and the cultural traditions of Goguryeo, Baekje, and Silla |
| Unified Silla & Balhae | 통일신라·발해 | 668–935 | Silla on the peninsula and Balhae to the north |
| Goryeo | 고려 | 918–1392 | Buddhism, celadon, printing, trade, and aristocratic politics |
| Joseon | 조선 | 1392–1910 | Neo-Confucian institutions, scholarship, science, and state records |
| Modern Korea | 근현대 | 1910–present | Colonial rule, liberation, division, war, and political and economic change |

The four featured subjects currently focus on Goryeo and Joseon. You can type questions about other periods directly into **Ask HAN**.

## How Ask HAN works

Selecting a featured subject puts its English and Korean names into a suggested question. The question asks for historical context and the kinds of primary sources a researcher could consult. Selecting a subject alone does not submit it.

When you choose **Investigate**, HAN sends the current question through its server to OpenAI. The assistant receives instructions to distinguish established facts from interpretation, acknowledge uncertainty, retain useful Korean names, and suggest relevant primary and scholarly sources. The response appears below the form as a **Research note**.

Each request stands alone. When asking a follow-up, include the subject, period, and claim you want to revisit. The previous note is not sent with your next question.

> **Before citing a claim**, check the underlying text, object record, or scholarly publication. Ask HAN does not search the institutions listed on the Sources page. Generated notes can contain errors, including incorrect dates, translations, and references.

## Where to look for evidence

The **Source registry** describes five institutions and their areas of interest. Direct collection integrations are planned. The registry currently serves as a guide for independent research.

| Institution | Useful starting point |
| --- | --- |
| National Institute of Korean History | Historical records and source texts in the Korean History Database |
| Academy of Korean Studies | Encyclopedic entries, biographies, and digital humanities resources |
| Kyujanggak Institute for Korean Studies | Royal and government documents, maps, and bibliographic records |
| National Museum of Korea | Museum catalog entries and evidence about materials, objects, and craftsmanship |
| Korea Heritage Service | Heritage records and digital documentation of cultural sites and objects |

Search with both the Korean name and its romanized form. When comparing sources, check who produced each one, when it was created, and what audience it addressed. A modern museum description and the object it describes can answer different questions.

## Inside the project

HAN uses **Next.js, React, and TypeScript**. The historical overviews and featured subjects are stored in the project. Readers can browse them independently of the AI assistant.

| Component | Role |
| --- | --- |
| [Historical data](lib/data.ts) | Defines the periods shared by Home and Timeline and the subjects shared by Home and Explore. |
| [Home](app/page.tsx) and [Timeline](app/timeline/page.tsx) | Present the same period records as an overview and a chronological sequence. |
| [Civilization Explorer](app/explore/page.tsx) | Builds suggested questions, accepts edits, and displays the returned research note. |
| Research assistant | Processes a submitted question on the server and requests a response through the OpenAI Responses API. |
| [Source registry](app/sources/page.tsx) | Lists institutions, collection descriptions, and integration status. |

The timeline currently operates at the period level. Event-level chronology and map links are future directions. For now, the most useful starting point is a specific question and a plan for checking the answer.
