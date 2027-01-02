# WRS Skill Hub

**การใช้ Ref Link:** ลิงก์ต้นทางเปิดเอกสารหรือ repo; Ref Link เปิดคลิป/บทความที่ใช้เป็นที่มาเพื่อดูตัวอย่างวิธีใช้ รายการที่เป็นชุดสามารถใช้ Ref Link ร่วมกันภายในกลุ่ม ไม่ถือว่าเป็นการติดตั้ง Skill แล้ว

**Agent Toolkit:** [เครื่องมือใหม่จากคลิป 26 ธ.ค.](#reel-toolkit) · [Spec-Driven Development](#spec-driven-development) · [API & Integration](#api-integration)

**Core Skills (ทุกโปรเจกต์):** [Task Observer และ Impeccable](#core-skills)

**คลังเอกสาร:** [SOP & Documentation](#sop-documentation)

**คลังออกแบบ:** [Meng To Skills: เว็บ 3D เกม และวิดีโอ](#mengto-skills)

**จัดการ Agent และงานองค์กร:** [Skill Management & Sync](#skill-sync) · [Knowledge Work Plugins](#knowledge-work-plugins) · [Knowledge Management](#knowledge-management)

**หมวดเพิ่มเติม:** [สื่อสารด้วยภาพ](#visual-communication) · [การตลาดและหา lead](#lead-research)

ศูนย์รวมสกิลของโปรเจกต์ เก็บสกิลที่เขียนเองไว้ในคลังนี้ และอ้างอิงปลั๊กอินภายนอกจากต้นทางเพื่ออัปเดตง่าย

**ข้ามไปที่:** [ผังสกิลทั้งหมด](#skill-map) · [พัฒนาโค้ด](#development) · [อ่านซอร์สและทำความเข้าใจแอป](#source-review) · [ตรวจแอปก่อนปล่อย](#release) · [เกมและพิกเซลอาร์ต](#creative) · [ค้นหาสกิล](#discovery) · [วิธีอัปเดต](#updates)

**สถานะ:** **มีไฟล์ในคลัง** = มี SKILL.md ใน repo นี้ แต่ยังไม่ได้ติดตั้งในโปรเจกต์อื่น · **ตั้งค่า Claude Code** = ประกาศใน .claude/settings.json ยังไม่ได้ยืนยันว่าติดตั้งในเครื่อง · **อ้างอิง** = ลิงก์ต้นทาง เลือกติดตั้งเองเมื่อจะใช้ · **รอยืนยัน** = ยังยืนยันไม่ได้ว่าเป็นตัวเดียวกับแหล่งแนะนำ

<a id="skill-map"></a>
## ผังสกิลทั้งหมด

```mermaid
flowchart LR
  root["WRS Skill Hub"]
  root --> apihub["API & Integration"]
  apihub --> publicapis["Public APIs · สารบัญ API สาธารณะ"]:::t
  root --> knowledgehub["Knowledge Management · คลังความรู้"]
  knowledgehub --> kmapp["Obsidian · แอปอ่านและจัดโน้ต"]:::t
  knowledgehub --> kmwiki["LLM Wiki · แนวทางให้ AI ดูแลวิกิ"]:::r
  knowledgehub --> wrsclaudeprojects["Claude Projects & Project Instructions · จัดบริบทและกติกาตามโปรเจกต์"]:::r
  knowledgehub --> kmskills["Obsidian Skills (7) · ชุดสกิลอ้างอิง"]:::r
  kmskills --> kmmarkdown["obsidian-markdown · โน้ตและลิงก์"]:::r
  kmskills --> kmbases["obsidian-bases · มุมมองและตัวกรอง"]:::r
  kmskills --> kmcanvas["json-canvas · แผนภาพ"]:::r
  kmskills --> kmcli["obsidian-cli · ค้นและแก้ Vault"]:::r
  kmskills --> kmheadless["obsidian-headless · Sync/Publish"]:::r
  kmskills --> kmdefuddle["defuddle · แปลงเว็บเป็น Markdown"]:::r
  kmskills --> kmknap["knap · เทมเพลต Markdown"]:::r
  root --> c0["SOP และเอกสาร"]
  c0 --> n0["thai-org-sop-writer"]:::f
  root --> c1["อ่านซอร์สแอป"]
  c1 --> n1["explain-app-source"]:::f
  root --> c2["ตรวจแอปก่อนปล่อย"]
  c2 --> n2["release-preflight"]:::f
  c2 --> n3["Playwright MCP / Playwright · ทดสอบเว็บและบันทึกเดโม"]:::t
  c2 --> n4["Supabase MCP"]:::t
  c2 --> n5["safe-anything"]:::t
  c2 --> n6["Context7"]:::t
  c2 --> promptfootest["Promptfoo · ทดสอบ prompt และ AI agent"]:::t
  c2 --> keploytest["Keploy · สร้าง API tests และ mocks"]:::t
  c2 --> wrsmobiletesters["Mobile Agent Testers · ทดสอบแอป iOS และ Android แบบหลาย Agent"]:::r
  root --> c3["พัฒนาโค้ด"]
  c3 --> sddguide["Spec-Driven Development · สเปกก่อนเขียนโค้ด"]:::r
  sddguide --> sddkit["GitHub Spec Kit · constitution/spec/plan/tasks"]:::r
  sddguide --> sddopen["OpenSpec · proposal/specs/design/tasks"]:::r
  sddguide --> wrssixdocs["Six-Document Planning · PRD, TRD, App Flow, Design, Schema และ Plan"]:::r
  sddguide --> wrsimprove["shadcn/improve · ตรวจ codebase และวางแผนปรับปรุง"]:::r
  c3 --> claude56guide["Claude Code 5.6 Playbook · แนวทางตั้งค่าและตรวจงาน"]:::r
  claude56guide --> claude56json["Claude 5.6 JSON Compatibility · ตรวจ schema, stop reason และ parse"]:::r
  c3 --> n7["Matt Pocock Skills (39)"]:::p
  c3 --> n8["Superpowers (15)"]:::p
  c3 --> n9["Ponytail (7)"]:::r
  c3 --> n10["Caveman (22)"]:::r
  root --> c4["ค้นหาสกิล"]
  c4 --> n11["Find Skills"]:::r
  root --> imageprompts["Image Prompt Recipes · ตัวอย่างคำสั่งภาพ"]
  imageprompts --> imageprompt0["/headshot · ภาพบุคคลสตูดิโอ"]:::r
  imageprompts --> imageprompt1["/360view · ภาพวัตถุหลายมุม"]:::r
  imageprompts --> imageprompt2["/blueprint · ไดอะแกรมโครงสร้าง"]:::r
  imageprompts --> imageprompt3["/layers · แยกส่วนประกอบเป็นชั้น"]:::r
  imageprompts --> imageprompt4["/magazinecover · หน้าปกนิตยสาร"]:::r
  imageprompts --> photoexpand["/PhotoExpand · ขยายขอบภาพ"]:::r
  imageprompts --> photog0["Photo Restoration"]
  photog0 --> photog0n0["Remove background people · ลบคนด้านหลัง"]:::r
  photog0 --> photog0n1["/openeyes · แก้ภาพตาหลับ"]:::r
  photog0 --> photog0n2["Deblur / Unblur · ลดความเบลอ"]:::r
  photog0 --> lowlightfix["/LowLightFix · แก้ภาพมืด"]:::r
  photog0 --> photog0n3["Restore old photo · ซ่อมรูปเก่า"]:::r
  photog0 --> photog0n4["Colorize · เติมสีภาพขาวดำ"]:::r
  imageprompts --> photog1["Portrait & Lifestyle"]
  photog1 --> photog1n0["/newhaircut · ลองทรงผม"]:::r
  photog1 --> photog1n1["/suitup · ลองชุดสูท"]:::r
  photog1 --> photog1n2["/streetfit · ลองชุดสตรีท"]:::r
  photog1 --> photog1n3["/dreamcar · ภาพคู่รถในฝัน"]:::r
  photog1 --> photog1n4["/tattoopreview · ลองรอยสัก"]:::r
  photog1 --> photog1n5["/fitnessposter · โปสเตอร์ฟิตเนส"]:::r
  root --> learningprompts["Learning & Visualization · สื่อการเรียนรู้"]
  learningprompts --> wrsillustrate["Illustrate · Interactive 3D Cutaway"]:::r
  learningprompts --> interactivelearn["/interactivevisualizelearning · แบบจำลองโต้ตอบ"]:::r
  learningprompts --> wrsquizme["/quizme · สร้างข้อสอบฝึกทำ"]:::r
  learningprompts --> wrsstickynote["/stickynote · สรุปโน้ตช่วยจำ"]:::r
  learningprompts --> wrsquestionpredictor["/questionpredictor · คาดแนวข้อสอบ"]:::r
  learningprompts --> wrsstorymode["/storymode · อธิบายเป็นเรื่องเล่า"]:::r
  learningprompts --> wrsstudyguide["/studyguide · แผนอ่านหนังสือ"]:::r
  imageprompts --> photog2["Couple Photography"]
  photog2 --> photog2n0["Walking candid · คู่รักเดินแคนดิด"]:::r
  photog2 --> photog2n1["Digicam flash · ภาพแฟลชดิจิแคม"]:::r
  photog2 --> photog2n2["Wide selfie · เซลฟี่คู่มุมกว้าง"]:::r
  photog2 --> photog2n3["Convex mirror · ภาพสะท้อนกระจกโค้ง"]:::r
  photog2 --> photog2n4["Photobooth · ตู้ถ่ายรูปคู่"]:::r
  photog2 --> photog2n5["/couplepolaroid · ภาพคู่สไตล์โพลารอยด์"]:::r
  photog2 --> photog2n6["/prewedding · ภาพพรีเวดดิ้งจำลอง"]:::r
  photog2 --> photog2n7["/anniversaryposter · โปสเตอร์วันครบรอบ"]:::r
  photog2 --> photog2n8["/oldcouple · จำลองภาพคู่เมื่อสูงวัย"]:::r
  photog2 --> photog2n9["/movieposter · ภาพคู่แนวโปสเตอร์ภาพยนตร์"]:::r
  imageprompts --> photog3["Family Memories"]
  photog3 --> photog3n0["/familyreunion · ภาพสมมติรวมครอบครัว"]:::r
  photog3 --> photog3n1["/framedmemory · จำลองภาพเก่าในกรอบ"]:::r
  photog3 --> photog3n2["/grownup · ภาพจำลองลูกตอนโต"]:::r
  photog3 --> photog3n3["/fathersdaycard · การ์ดวันพ่อ"]:::r
  photog3 --> photog3n4["/withdad · ภาพคู่พ่อและลูก"]:::r
  photog3 --> photog3n5["/childhood · ภาพความทรงจำวัยเด็กกับพ่อ"]:::r
  imageprompts --> photog4["Creative Concept"]
  photog4 --> photog4n0["/bts · จำลองเบื้องหลังการถ่ายทำ"]:::r
  photog4 --> photog4n1["/adcreative · ภาพโฆษณาครีเอทีฟ"]:::r
  photog4 --> photog4n2["/impossibleangle · มุมกล้องเหนือจริง"]:::r
  photog4 --> photog4n3["/surreal · ภาพเหนือจริง"]:::r
  photog4 --> photog4n4["/ViralDoublexposure · ภาพซ้อนสองชั้น"]:::r
  photog4 --> photog4n5["/PaparazziEditorial · ภาพสตรีทแบบ editorial"]:::r
  photog4 --> photog4n6["/microworld · โลกจิ๋ว"]:::r
  photog4 --> photog4n7["/zerogravityeditorial · แฟชั่นไร้แรงโน้มถ่วง"]:::r
  imageprompts --> photog5["Visual Try-On & Interior"]
  photog5 --> photog5n0["/repaint · ลองสีผนังห้อง"]:::r
  photog5 --> photog5n1["/glasses · จำลองการลองแว่น"]:::r
  photog5 --> photog5n2["/tvsize · จำลองขนาดทีวี"]:::r
  photog5 --> photog5n3["/furnish · ตกแต่งห้องจำลอง"]:::r
  imageprompts --> photog6["Fashion Styling"]
  photog6 --> photog6n0["/outfitcheck · วิเคราะห์และทดลองชุด"]:::r
  photog6 --> photog6n1["/personalcolor · ลองชุดโทนสีส่วนตัว"]:::r
  photog6 --> photog6n2["/bagflatlay · จัดภาพกระเป๋าแบบ flat lay"]:::r
  photog6 --> photog6n3["/lookbook · ภาพชุดแฟชั่นหลายลุค"]:::r
  photog6 --> photog6n4["/makeuplook · จำลองลุคแต่งหน้า"]:::r
  imageprompts --> photog7["Product Marketing"]
  photog7 --> photog7n0["/ugcmaster · /ugcpro · ภาพพรีเซนเตอร์สินค้า AI"]:::r
  photog7 --> photog7n1["/selfie · ภาพเซลฟี่นำเสนอสินค้า"]:::r
  photog7 --> photog7n2["/infographic · อินโฟกราฟิกสินค้า"]:::r
  photog7 --> photog7n3["/illustration · ภาพสินค้าแนว Illustration"]:::r
  photog7 --> photog7n4["/newyearsale · โปสเตอร์โปรโมชันปีใหม่"]:::r
  photog7 --> photog7n5["/newyeargift · ภาพแนะนำของขวัญปีใหม่"]:::r
  photog7 --> photog7n6["/doubledaysale · โปสเตอร์แคมเปญวันเลขคู่"]:::r
  photog7 --> photog7n7["/christmassale · โปสเตอร์โปรโมชันคริสต์มาส"]:::r
  imageprompts --> foodphoto["Food Photography"]
  foodphoto --> foodshot["/FoodShot · ภาพอาหาร"]:::r
  root --> c5["สื่อสารด้วยภาพ"]
  c5 --> n12["Show Me"]:::r
  root --> c6["พัฒนาเกม"]
  c6 --> n13["console-skill (11)"]:::r
  c6 --> n14["pixelcore · รอยืนยัน"]:::r
  c6 --> n15["awesome-gamedev-agent-skills (83)"]:::r
  c6 --> clayengine["Clay Engine · Game engine 2D/3D แบบ code-first"]:::t
  c6 --> wrsspriteforge["Agent Sprite Forge · Pixel Art, Sprite animation, แผนที่และเกม HTML"]:::r
  c6 --> wrspixelfx["pixelfx · คลังเอฟเฟกต์ Pixel Art จากโค้ด"]:::r
  root --> c7["สร้าง Game Assets"]
  c7 --> n16["pxl"]:::r
  c7 --> n17["vex"]:::r
  c7 --> n18["kiln"]:::r
  c7 --> n19["loom"]:::r
  c7 --> n20["chirp"]:::r
  root --> c8["เว็บ 3D และวิดีโอ"]
  c8 --> n21["MengTo/Skills (310)"]:::r
  root --> c9["การตลาดและหา lead"]
  c9 --> n22["Sellbird · แอป"]:::r
  root --> c10["จัดการและ Sync สกิล"]
  c10 --> n23["Skill Hub · อ้างอิง / archived"]:::r
  c10 --> skillsjanitor["skills-janitor · ตรวจ Skill ซ้ำและไม่ใช้"]:::t
  c10 --> wrsaitmpl["Claude Code Templates (AITMPL) · ค้นหา Skills, Agents, Hooks และ MCP"]:::r
  c10 --> wrsskillcreator["skill-creator · สร้าง ทดสอบ และปรับปรุง Skill"]:::r
  c10 --> wrsclaudevideo["claude-video (Watch) · อ่านภาพและ Transcript พร้อมเวลา เพื่อสรุปเป็น Skill"]:::r
  root --> c11["งานองค์กรและ Cowork"]
  c11 --> n24["Knowledge Work Plugins"]:::r
  root --> core["Core Skills · ทุกโปรเจกต์"]
  core --> taskobserver["Task Observer · เรียนรู้จากงาน"]:::r
  core --> impeccable["Impeccable · คุณภาพ UI/UX"]:::r
  root --> reels0["พัฒนาและจัดทีม Agent"]
  reels0 --> reel0n0["Agency Agents · บทบาทผู้เชี่ยวชาญหลายฝ่าย"]:::r
  reels0 --> wrsagentnative["Agent-Native · Framework สำหรับ UI และ AI Agent"]:::r
  reels0 --> reel0n1["Agent Skills · วงจร spec/plan/build/test/review/ship"]:::r
  reels0 --> reel0n2["BMAD Method · วางแผน ออกแบบ และทดสอบระบบงานใหญ่"]:::r
  reels0 --> wrshermes["Hermes Agent · Memory, Skills และ Computer Use (2 คลิป)"]:::t
  reels0 --> wrsskydive["Skydive · สั่งคอมด้วยเสียงและหน้าจอ"]:::t
  reels0 --> wrsopensky["Opensky · Desktop Agent local/cloud"]:::t
  reels0 --> wrsecc["ECC (Everything Claude Code) · Skills, Agents, Hooks และ Rules"]:::r
  root --> reels1["ประหยัดโควตาและจำบริบท"]
  reels1 --> reel1n0["Headroom · บีบ logs และ tool outputs ก่อนเข้า LLM"]:::r
  reels1 --> reel1n1["Claude-Mem · เก็บบทเรียนและบริบทข้าม session"]:::r
  reels1 --> tokenoptimizer["token-optimizer · ตรวจต้นทุน token และ context"]:::t
  reels1 --> squeeztool["squeez · ย่อ tool outputs"]:::t
  reels1 --> claudecoderouter["claude-code-router · เลือกและสลับโมเดล"]:::t
  root --> privacyhub["AI Privacy & Security · ความเป็นส่วนตัว"]
  privacyhub --> wrsprivacy["AI Privacy & Training Opt-out Checklist · ChatGPT, Gemini, Claude"]:::r
  privacyhub --> snykagentscan["Snyk Agent Scan · ตรวจความเสี่ยง Skill และ MCP"]:::t
  privacyhub --> nvidiaskillspector["NVIDIA SkillSpector · ประเมินความเสี่ยง Skill ก่อนติดตั้ง"]:::t
  privacyhub --> wrsdarkmoon["DarkMoon · เครื่องมือประเมินความปลอดภัยด้วย AI สำหรับระบบที่ได้รับอนุญาต"]:::t
  privacyhub --> wrsosinthunter["OsintHunter 2.0 · ตรวจสอบแหล่งข้อมูลและหลักฐานภาพ/เอกสาร"]:::t
  privacyhub --> wrshexstrike["HexStrike AI · MCP สำหรับประเมินความปลอดภัยที่ได้รับอนุญาต"]:::t
  privacyhub --> wrscyberstrike["CyberStrike · ประเมินความปลอดภัยและรายงานช่องโหว่"]:::t
  root --> reels2["ทำความเข้าใจโค้ดและไดอะแกรม"]
  reels2 --> reel2n0["Graphify · สร้างกราฟความสัมพันธ์ของโค้ดและเอกสาร"]:::r
  reels2 --> reel2n1["Understand Anything · สำรวจ codebase ผ่าน knowledge graph"]:::r
  reels2 --> reel2n2["Diagram Design · HTML/SVG แก้ไขได้ · 54 แบบ"]:::r
  reels2 --> reel2git1["Gitingest · รวมซอร์สเป็นข้อความให้ AI"]:::t
  reels2 --> reel2git2["GitDiagram · สร้างผังสถาปัตยกรรมจาก Repo"]:::t
  reels2 --> reel2n3["REA · อ้างอิงการวิเคราะห์ซอฟต์แวร์ที่ได้รับอนุญาต"]:::r
  root --> reels3["ค้นคว้าและจัดหมวดข้อมูล"]
  reels3 --> reel3n0["Last 30 Days · สรุปข้อมูลและกระแสจาก 30 วันล่าสุด"]:::r
  reels3 --> reel3n1["Agent Reach · ค้นและอ่านเนื้อหาสาธารณะที่เข้าถึงได้"]:::r
  reels3 --> reel3n2["Laya · จัดประเภทข้อความ ให้คะแนน หรือตัดสินแบบ yes/no"]:::r
  reels3 --> wrsdaytrader["Day Trader Skill · ค้นคว้าหุ้นและจำลองการเทรด (Finance/Trading)"]:::r
  root --> reels4["สร้างสื่อและ UI"]
  reels4 --> reel4n0["VoiceStudio · สร้างเสียงพูดและถอดเสียงบนเครื่อง"]:::r
  reels4 --> wrsearshot["Earshot · วิเคราะห์เสียง ตรวจจังหวะ และสร้าง Sound Effects สำหรับเกมและวิดีโอ"]:::r
  reels4 --> wrshuashumotion["huashu-motion · สร้างคลิปเปิดตัวสินค้าและเว็บด้วยแอนิเมชันจากโค้ด"]:::r
  reels4 --> wrsrossarkmotion["rossark-motion · ทำ SVG มาสคอต ไอคอน โลโก้ และตัวละครให้เคลื่อนไหวใน React Native หรือ SwiftUI"]:::r
  reels4 --> wrstakeone["take-one · เวิร์กโฟลว์สร้างคลิปจากบรีฟ ตั้งแต่บท ภาพ เสียง การตัดต่อ และรอบรีวิว"]:::r
  reels4 --> wrsreanimate["reanimate · ศึกษาจังหวะและโครงสร้างแอนิเมชันจากสื่ออ้างอิงที่ได้รับอนุญาต และสร้างงาน HTML/GSAP พร้อมตรวจเฟรม"]:::r
  reels4 --> wrsargo["Argo · สร้างวิดีโอเดโมเว็บแอปจาก Playwright พร้อมบันทึกจอ คำบรรยาย และเสียงพากย์"]:::r
  reels4 --> wrsexplainroo["explainroo · สร้างวิดีโออธิบายและเดโมจากสคริปต์ มีเสียงบรรยาย จังหวะคำ และเรนเดอร์ MP4"]:::r
  reels4 --> wrsvideodirector["video-director · แนวทางกำกับและตรวจคุณภาพวิดีโอแบบ code-rendered HTML/Canvas"]:::r
  reels4 --> reel4n1["HyperFrames · สร้างและแก้ไขวิดีโอ HTML/CSS แล้วเรนเดอร์ MP4"]:::r
  reels4 --> wrsghostedit["Ghost Editor · ตัดต่อคลิปพูดหน้ากล้อง (2 คลิป)"]:::r
  reels4 --> wrsffmpegskill["FFmpeg Skill · Agent ควบคุม FFmpeg (2 คลิป)"]:::r
  reels4 --> wrsclaudeshorts["Claude Shorts · วิดีโอยาวเป็นคลิปสั้น (2 คลิป)"]:::r
  reels4 --> wrshiggsfield["Higgsfield Skills · สร้างภาพและวิดีโอ AI"]:::r
  reels4 --> wrsopenmontage["OpenMontage · ระบบผลิตวิดีโอด้วย Agent"]:::t
  reels4 --> wrsreelmimic["ReelMimic · สร้างแอนิเมชัน 2D จากแนวทางอ้างอิง"]:::r
  reels4 --> wrsiartmotion["Motion Skills · ชุดสกิล Motion Graphics"]:::r
  reels4 --> wrsytmedia["yt-dlp · นำเข้าสื่อที่มีสิทธิ์"]:::t
  reels4 --> wrswhisperasr["Whisper · ถอดเสียงเป็นข้อความ"]:::t
  reels4 --> wrsthreejsskills["Three.js Skills · สร้างฉาก 3D ด้วย Three.js"]:::r
  reels4 --> wrsawesomeclaudevideo["Awesome Claude Video Skills · สารบัญเครื่องมือวิดีโอ AI"]:::r
  reels4 --> wrsmotiondesign["Motion Design · Timing, easing และ choreography"]:::r
  reels4 --> wrsremotion["Remotion Skills · วิดีโอจาก React แบบควบคุมเฟรม"]:::r
  reels4 --> wrsgsap["GSAP Skills · Timeline และแอนิเมชันเว็บ"]:::r
  reels4 --> wrsmanim["Manim Skill · กราฟและสมการเคลื่อนไหว"]:::r
  reels4 --> wrsffmpeg["FFmpeg · ตัดต่อและเรนเดอร์ไฟล์วิดีโอ"]:::t
  reels4 --> wrsmoviepy["MoviePy · ตัดต่อวิดีโอด้วย Python"]:::t
  reels4 --> wrsmcpblender["MCP for Blender · ควบคุมงานโมเดลและฉาก 3D"]:::t
  reels4 --> wrsnueahouse["Nuea AI Blender House Skill · โมเดลบ้าน 3D ใน Blender"]:::r
  reels4 --> wrscadcraft["CADCraft · เขียนแบบ CAD ด้วย AI"]:::r
  reels4 --> wrsexplainervideo["Explainer Video · สร้างวิดีโออธิบาย 2D/3D จากโค้ดและเรนเดอร์ MP4"]:::r
  reels4 --> wrslemoopuscar["Lemo-Opuscar · 99 สไตล์วิดีโอจากโค้ด"]:::r
  reels4 --> wrsvideoedit["Claude Video Editing · ตัวอย่างคำสั่งตัดต่อวิดีโอ 5 แบบ"]:::r
  reels4 --> reel4n2["Shaders · เอฟเฟกต์ภาพ WebGPU สำหรับเว็บและ UI"]:::r
  root --> extras0["งานเขียนและการตลาด"]
  extras0 --> extra0n0["Humanizer · เกลาภาษาให้กระชับเป็นธรรมชาติ"]:::r
  extras0 --> wrsclaudepromptrecipes["Claude Prompt Recipes · วิจารณ์ตรงประเด็น สร้าง Artifact เกลาภาษา และลงลึก"]:::r
  extras0 --> extra0n1["Marketing Skills · SEO, CRO, copywriting และวัดผลการตลาด"]:::r
  extras0 --> wrssocialmedia["Social Media Skills (17) · งานเขียน ค้นคว้า และวิเคราะห์โพสต์"]:::r
  extras0 --> wrstrypost["TryPost · ระบบวางแผนโพสต์และตั้งเวลาเผยแพร่ข้ามแพลตฟอร์ม มี MCP และ REST API"]:::t
  extras0 --> wrsfbworkflow["AI Video & Facebook Workflow · แนวทางวิเคราะห์หัวข้อ วางแผน สร้างและตรวจคลิป เตรียมร่างโพสต์ Facebook"]:::r
  extras0 --> wrsyoutubestarter["YouTube Channel Starter Prompts · วางช่อง คลิป ปก และวิเคราะห์ผล"]:::r
  root --> extras1["ออกแบบ UI และเอกสาร"]
  extras1 --> extra1n0["Taste Skill · จัด art direction และตรวจเว็บให้มีเอกลักษณ์ · มี Ref Link"]:::r
  extras1 --> wrsvercelwebguidelines["Vercel Web Design Guidelines · UI audit และ accessibility"]:::r
  extras1 --> wrsfrontenddesign["frontend-design · ออกแบบ UI สี ฟอนต์และเลย์เอาต์"]:::r
  extras1 --> wrsunslop["Unslop · ตรวจและเกลา UI ที่ดูเป็น AI"]:::r
  extras1 --> wrshallmark["Hallmark · ออกแบบและ audit เว็บ"]:::r
  extras1 --> wrsatropos["Atropos · 3D parallax hover"]:::t
  extras1 --> wrsreactbits["React Bits · React components เคลื่อนไหว"]:::t
  extras1 --> wrsmotionsites["MotionSites · เทมเพลตเว็บเคลื่อนไหว"]:::t
  extras1 --> wrsastryx["Astryx · Design System ของ Meta สำหรับ React และ StyleX · มี Ref Link"]:::t
  extras1 --> wrswondelaiux["Wondelai UX Design Skills (9) · รีวิว UI/UX อิงแนวคิดดีไซน์"]:::r
  wrswondelaiux --> wrswondelaiux0["refactoring-ui · จัดลำดับสายตา ระยะห่าง สี และคอนทราสต์"]:::r
  wrswondelaiux --> wrswondelaiux1["ux-heuristics · ตรวจการนำทางและลดภาระการตัดสินใจของผู้ใช้"]:::r
  wrswondelaiux --> wrswondelaiux2["design-everyday-things · ตรวจความชัดเจนของการควบคุมและ feedback หลังใช้งาน"]:::r
  wrswondelaiux --> wrswondelaiux3["hooked-ux · ทบทวนเหตุผลที่ผู้ใช้กลับมาใช้ โดยไม่ใช้รูปแบบบังคับหรือหลอกลวง"]:::r
  wrswondelaiux --> wrswondelaiux4["microinteractions · ออกแบบสถานะและการตอบสนองของปุ่ม ฟอร์ม และการโหลด"]:::r
  wrswondelaiux --> wrswondelaiux5["lean-ux · ตั้งสมมติฐาน ทดลองต้นแบบ และทบทวนข้อมูลผู้ใช้"]:::r
  wrswondelaiux --> wrswondelaiux6["web-typography · ตรวจการอ่าน ฟอนต์ ขนาดตัวอักษร และลำดับหัวข้อ"]:::r
  wrswondelaiux --> wrswondelaiux7["ios-hig-design · ทบทวนความสอดคล้องของ UI กับแนวทางแพลตฟอร์ม Apple"]:::r
  wrswondelaiux --> wrswondelaiux8["steve-jobs-design-review · ทบทวนความเรียบง่าย ความสอดคล้อง และคุณค่าของผลิตภัณฑ์"]:::r
  extras1 --> extra1n1["UI UX Pro Max · เลือกสี ฟอนต์ layouts และ design system · คลิปตรงหัวข้อ ยังไม่ยืนยันชื่อ"]:::r
  extras1 --> extra1n2["Archify · สร้างไดอะแกรมแบบโต้ตอบจากคำอธิบาย"]:::r
  extras1 --> extra1n3["PPT Master · สร้าง PPTX ที่แก้ไขวัตถุได้จากเอกสาร"]:::r
  extras1 --> extra1n4["Anthropic Skills · ตัวอย่าง skills สำหรับ Word, PDF, PowerPoint และ Excel"]:::r
  root --> extras2["Local AI Models — ไม่ใช่ Skill"]
  extras2 --> extra2n0["Inkling 2 Mini · โมเดล open weights รับข้อความและภาพ ตอบข้อความ รัน local ได้"]:::r
  extras2 --> wrsinferenceopt["Inference Optimisation · Skill สำหรับวัดและปรับความเร็ว Local LLM เช่น decode, prefill, KV cache และเวลาเริ่มตอบ ภายใต้ข้อจำกัดหน่"]:::r
  classDef f fill:#378add,stroke:#185fa5,color:#ffffff
  classDef p fill:#7f77dd,stroke:#534ab7,color:#ffffff
  classDef r stroke-dasharray:5 4
  classDef t stroke-dasharray:1 3
```

**สีน้ำเงิน** = มีไฟล์ในคลัง · **สีม่วง** = ตั้งค่า Claude Code · **เส้นประ** = อ้างอิง · **เส้นจุด** = เครื่องมือประกอบ · ตัวเลขในวงเล็บ = จำนวนสกิลย่อยที่ต้นทาง ณ 24 ธ.ค. 2569

รายชื่อสกิลย่อยทั้งหมดอยู่ใน [ผังแบบละเอียด](docs/skills-home-diagram.html) ดาวน์โหลดแล้วเปิดในเบราว์เซอร์ เปิดปิดหมวดและค้นหาชื่อได้ (GitHub แสดงไฟล์นี้เป็นโค้ด)

<a id="image-prompt-recipes"></a>
## Image Prompt Recipes — ตัวอย่างคำสั่งสร้างภาพ

**อ้างอิง Prompt ไม่ใช่ Skill หรือคำสั่งระบบที่ยืนยันแล้ว** · ที่มา: [คลิป Qi AI & Tech](https://www.facebook.com/reel/2169608350628768/) แสดงชื่อคำสั่ง 5 แบบ ส่วนชุด 150+ Prompt ที่แจกทาง DM ยังไม่ได้รับ ด้านล่างเป็น Prompt ที่เขียนขึ้นใหม่ตามแนวคิดในคลิป ไม่ใช่ข้อความต้นฉบับหรือการรับรองว่าจะได้ภาพเหมือนตัวอย่าง

| ชื่อในคลิป | นิยาม | Prompt ตัวอย่างสำหรับคัดลอก |
|---|---|---|
| `/headshot` | ภาพบุคคลสตูดิโอ | ใช้ภาพบุคคลที่แนบเป็นต้นแบบ สร้างภาพ headshot ระดับไหล่ขึ้นไป แสงสตูดิโอนุ่ม พื้นหลังเรียบ คงใบหน้าและเอกลักษณ์เดิม · [Ref Link](https://www.facebook.com/reel/2169608350628768/) |
| `/360view` | ภาพวัตถุหลายมุม | สร้างภาพ turntable sheet จากวัตถุในภาพอ้างอิง มุมหน้า ข้าง หลัง และมุมเฉียง รักษารูปทรง สี และสัดส่วนเดียวกัน; มุมที่มองไม่เห็นเป็นการตีความ · [Ref Link](https://www.facebook.com/reel/2169608350628768/) |
| `/blueprint` | ไดอะแกรมโครงสร้าง | สร้างภาพแผนผังโครงสร้างแบบ blueprint จากภาพที่แนบ พร้อมป้ายกำกับส่วนที่สังเกตได้ ระบุส่วนที่สมมติ ไม่อ้างขนาดจริงถ้าไม่มีข้อมูล · [Ref Link](https://www.facebook.com/reel/2169608350628768/) |
| `/layers` | แยกส่วนประกอบเป็นชั้น | จัดภาพแบบ exploded/layered view แยกส่วนประกอบที่เห็นได้อย่างมีลำดับ คงสีและรูปทรงเดิม ไม่อ้างองค์ประกอบภายในที่ยืนยันไม่ได้ · [Ref Link](https://www.facebook.com/reel/2169608350628768/) |
| `/magazinecover` | หน้าปกนิตยสาร | ออกแบบหน้าปกนิตยสารจากภาพแนบ จัดลำดับหัวเรื่องและพื้นที่ข้อความ ใช้ชื่อและคำโปรยที่ผู้ใช้กำหนด ไม่เติมโลโก้หรือข้อความอ้างข้อเท็จจริงเอง · [Ref Link](https://www.facebook.com/reel/2169608350628768/) |
| `/PhotoExpand` | ขยายขอบภาพ (Outpainting) | ขยายผืนภาพตามอัตราส่วนที่ระบุ เติมฉากต่อเนื่องตามแสง สีและมุมกล้อง คงภาพต้นฉบับและตัวแบบ ไม่อ้างบริเวณที่สร้างใหม่เป็นภาพจริง · [Ref Link](https://www.facebook.com/reel/1115455401290948/) |

ที่มาเพิ่มเติมสำหรับ /PhotoExpand, /Unblur, /LowLightFix และ /FoodShot: [Ai ตัดต่อคลิปนี้ให้หน่อย](https://www.facebook.com/reel/1115455401290948/) · ตรวจ 27 ธ.ค. 2569 · เป็นชื่อเรียก Prompt ไม่ใช่คำสั่งระบบ; ตัวอย่างเขียนขึ้นใหม่

แนบภาพที่มีสิทธิ์ใช้และระบุสิ่งที่ห้ามเปลี่ยนก่อนส่ง Prompt; สำหรับ blueprint หรือ 360view ที่ต้องการข้อมูลเชิงวิศวกรรม ให้ใช้แบบวัด/โมเดลจริงเพิ่มเติม ไม่ใช้ภาพสังเคราะห์แทนข้อมูลวัดจริง

### Photo Restoration

ที่มา: [คลิป Qi AI & Tech](https://www.facebook.com/reel/1740939167591947/) · ชื่อแบบที่ไม่ขึ้นต้น / เป็นชื่อเรียกในคลัง ไม่ได้ยืนยันคำสั่งในคลิป · ตัวอย่าง Prompt เขียนใหม่ ไม่ใช่ชุดแจกทาง DM

| ชื่อ | นิยาม | Prompt ตัวอย่าง |
|---|---|---|
| `Remove background people` | ลบคนด้านหลัง | ลบเฉพาะคนที่ผู้ใช้ระบุด้านหลัง เติมฉากให้ต่อเนื่อง รักษาบุคคลหลัก แสง และองค์ประกอบเดิม · [Ref Link](https://www.facebook.com/reel/1740939167591947/) |
| `/openeyes` | แก้ภาพตาหลับ | แก้เฉพาะดวงตาที่ปิดให้เปิดเป็นธรรมชาติ ใช้ภาพอ้างอิงใบหน้าเพิ่มเติมหากมี รักษาเอกลักษณ์ ท่าทาง และแสงเดิม · [Ref Link](https://www.facebook.com/reel/1740939167591947/) |
| `Deblur` / `/Unblur` | ลดความเบลอ | เพิ่มความชัดอย่างพอดี ลด noise และขอบฟุ้ง ไม่แต่งรายละเอียดที่ไม่ปรากฏให้เป็นข้อเท็จจริง · [Ref Link](https://www.facebook.com/reel/1115455401290948/) · [Ref Link](https://www.facebook.com/reel/1740939167591947/) |
| `/LowLightFix` | ปรับภาพแสงน้อย | ยกคืนรายละเอียดเงาที่มีอยู่ ปรับ white balance ลด noise และรักษาสีผิว ไฮไลต์ ตัวแบบและรายละเอียดจริง ไม่ทำให้ภาพกลางคืนดูเป็นกลางวันโดยไม่ขอ · [Ref Link](https://www.facebook.com/reel/1115455401290948/) |
| `Restore old photo` | ซ่อมรูปเก่า | ลดรอยขีด คราบ และส่วนชำรุด รักษาองค์ประกอบ สีเดิม และใบหน้าตามข้อมูลที่เห็นได้ · [Ref Link](https://www.facebook.com/reel/1740939167591947/) · [Ref Link](https://www.facebook.com/reel/1638739908032058/) · [Ref Link](https://www.facebook.com/reel/1432042415354400/) |
| `Colorize` | เติมสีภาพขาวดำ | เติมสีอย่างสมจริงตามยุคและสภาพแสง รักษาโครงสร้างเดิม ระบุว่าสีที่ไม่ได้อ้างอิงเป็นการตีความ · [Ref Link](https://www.facebook.com/reel/1740939167591947/) · [Ref Link](https://www.facebook.com/reel/1638739908032058/) |

### Food Photography — ภาพอาหาร

ที่มา: [Ai ตัดต่อคลิปนี้ให้หน่อย](https://www.facebook.com/reel/1115455401290948/) · Prompt ตัวอย่างเขียนใหม่ ไม่ใช่คำสั่งระบบ

| ชื่อ | นิยาม | Prompt ตัวอย่าง |
|---|---|---|
| `/FoodShot` | ภาพอาหารแบบเมนู | ใช้รูปอาหารอ้างอิง จัดแสงนุ่ม โทนสีธรรมชาติ เน้นเนื้อสัมผัสและจานอาหาร รักษาวัตถุดิบ ปริมาณ และหน้าตาจริง ไม่เติมเครื่องปรุงหรือเพิ่มชิ้นอาหารที่ไม่ได้มีอยู่ · [Ref Link](https://www.facebook.com/reel/1115455401290948/) |

### Portrait & Lifestyle

ที่มา: [คลิป Qi AI & Tech](https://www.facebook.com/reel/2908771572855743/) · ชื่อแบบ / ตามคำบรรยายคลิป · ตัวอย่าง Prompt เขียนใหม่ ไม่ใช่ชุดแจกทาง DM

| ชื่อ | นิยาม | Prompt ตัวอย่าง |
|---|---|---|
| `/newhaircut` | ลองทรงผม | สร้างภาพลองทรงผมตามทรงที่ระบุ ใช้ใบหน้าเดิม รักษาสัดส่วนและแสง ไม่เปลี่ยนรายละเอียดอื่น · [Ref Link](https://www.facebook.com/reel/2908771572855743/) |
| `/suitup` | ลองชุดสูท | เปลี่ยนเสื้อผ้าเป็นชุดสูทที่ระบุ ให้ขนาดพอดีตัว คงใบหน้า ท่าทาง และพื้นหลังเดิม · [Ref Link](https://www.facebook.com/reel/2908771572855743/) |
| `/streetfit` | ลองชุดสตรีท | เปลี่ยนเสื้อผ้าเป็น streetwear ที่ระบุ ให้สี วัสดุ และเงาสมจริง โดยคงใบหน้าและรูปร่างเดิม · [Ref Link](https://www.facebook.com/reel/2908771572855743/) |
| `/dreamcar` | ภาพคู่รถในฝัน | สร้างภาพสมมติของบุคคลในภาพคู่กับรถรุ่นและสีที่ระบุ จัดแสงและฉากให้กลมกลืน ไม่สื่อว่าเป็นหลักฐานการครอบครองรถ · [Ref Link](https://www.facebook.com/reel/2908771572855743/) |
| `/tattoopreview` | ลองรอยสัก | วางลายสักตัวอย่างที่ผู้ใช้ให้บนตำแหน่งผิวที่กำหนด ปรับตามมุมและแสง เป็นภาพจำลองเท่านั้น · [Ref Link](https://www.facebook.com/reel/2908771572855743/) |
| `/fitnessposter` | โปสเตอร์ฟิตเนส | จัดภาพบุคคลเป็นโปสเตอร์กีฬา ใช้ข้อความและโทนที่กำหนด คงเอกลักษณ์ ไม่เปลี่ยนรูปร่างโดยไม่ขอ · [Ref Link](https://www.facebook.com/reel/2908771572855743/) |

### Couple Photography

ที่มา: [คลิป Qi AI & Tech](https://www.facebook.com/reel/4781149152170441/) · ชื่อด้านล่างเป็นชื่อเรียกในคลังตาม 5 สไตล์ที่คลิปอธิบาย ตัวอย่าง Prompt เขียนใหม่ ไม่ใช่ชุดแจกทาง DM ใช้ภาพอ้างอิงของบุคคลที่ยินยอมและนำภาพที่สร้างไปใช้อย่างไม่ทำให้เข้าใจผิด

| ชื่อ | นิยาม | Prompt ตัวอย่าง |
|---|---|---|
| Walking candid | คู่รักเดินแคนดิด | ใช้ภาพอ้างอิงของทั้งสอง สร้างภาพเดินเคียงกัน มองหน้ากันเป็นธรรมชาติ มุมกล้อง 35mm แสงแดดนุ่ม มี motion blur เบา ๆ ที่ฉากหลัง · [Ref Link](https://www.facebook.com/reel/4781149152170441/) |
| Digicam flash | ภาพแฟลชดิจิแคม | สร้างภาพคู่สไตล์กล้องดิจิทัลยุค 2000 แฟลชตรง โทนสีเป็นธรรมชาติ มี grain เล็กน้อย จัดท่าทางสบาย ๆ · [Ref Link](https://www.facebook.com/reel/4781149152170441/) |
| Wide selfie | เซลฟี่คู่มุมกว้าง | สร้างภาพถ่ายคู่แบบเซลฟี่ระยะใกล้ เลนส์มุมกว้าง เส้นเพอร์สเปกทีฟสมจริง คงรายละเอียดใบหน้าทั้งสอง · [Ref Link](https://www.facebook.com/reel/4781149152170441/) |
| Convex mirror | ภาพสะท้อนกระจกโค้ง | สร้างภาพคู่ผ่านกระจกนูน ให้เงาสะท้อนและสัดส่วนตามความโค้ง ฉากรอบตัวสอดคล้องกัน ไม่สร้างคนเพิ่ม · [Ref Link](https://www.facebook.com/reel/4781149152170441/) |
| Photobooth | ตู้ถ่ายรูปคู่ | สร้างแถบโฟโต้บูธ 4 ช่อง ท่าทางแตกต่างกันแต่คงใบหน้า เสื้อผ้า แสง และฉากเดียวกัน รูปแบบจัดพิมพ์เรียบง่าย · [Ref Link](https://www.facebook.com/reel/4781149152170441/) |

#### Couple Celebrations — ภาพคู่และโอกาสพิเศษ

ที่มา: [คลิป Qi AI & Tech](https://www.facebook.com/reel/1843882903887014/) · ตัวอย่าง Prompt เขียนใหม่ ไม่ใช่ชุดแจกทาง DM

| ชื่อ | นิยาม | Prompt ตัวอย่าง |
|---|---|---|
| `/couplepolaroid` | ภาพคู่สไตล์โพลารอยด์ | สร้างภาพถ่ายคู่จากภาพอ้างอิงที่ได้รับอนุญาต แบบกล้อง instant film มีขอบขาว แสงนุ่มและ grain เล็กน้อย คงใบหน้าและเอกลักษณ์ทั้งคู่ · [Ref Link](https://www.facebook.com/reel/1843882903887014/) |
| `/prewedding` | ภาพพรีเวดดิ้งจำลอง | จัดฉากพรีเวดดิ้งสมมติในสถานที่และชุดที่ผู้ใช้ต้องการ จัดแสงโรแมนติกและท่าทางเป็นธรรมชาติ คงบุคคลเดิม ไม่อ้างว่าเคยถ่ายจริง · [Ref Link](https://www.facebook.com/reel/1843882903887014/) |
| `/anniversaryposter` | โปสเตอร์วันครบรอบ | ออกแบบโปสเตอร์จากภาพคู่ ใส่ชื่อ วันที่ และข้อความที่ผู้ใช้กำหนด ตรวจตัวสะกดและจัดพื้นที่ข้อความให้ชัด · [Ref Link](https://www.facebook.com/reel/1843882903887014/) |
| `/oldcouple` | จำลองภาพคู่เมื่อสูงวัย | สร้างภาพคู่จำลองเมื่อทั้งสองอายุสูงขึ้นตามอายุที่ระบุ คงลักษณะเด่นของบุคคล ไม่อ้างว่าทำนายหน้าตาจริงได้ · [Ref Link](https://www.facebook.com/reel/1843882903887014/) |
| `/movieposter` | ภาพคู่แนวโปสเตอร์ภาพยนตร์ | สร้างโปสเตอร์ภาพยนตร์สมมติจากภาพคู่ เลือกอารมณ์ภาพและแสงตามแนวเรื่อง ใช้ชื่อเรื่องและข้อความที่ผู้ใช้ระบุ ไม่สื่อว่าเป็นภาพยนตร์จริง · [Ref Link](https://www.facebook.com/reel/1843882903887014/) |

### Family Memories

ที่มา: [คลิป Qi AI & Tech](https://www.facebook.com/reel/1638739908032058/) · ตัวอย่าง Prompt เขียนใหม่ ไม่ใช่ชุดแจกทาง DM

| ชื่อ | นิยาม | Prompt ตัวอย่าง |
|---|---|---|
| `/familyreunion` | ภาพสมมติรวมครอบครัว | สร้างภาพที่ระลึกจากรูปเก่าและภาพบุคคลเพิ่มเติมที่ได้รับอนุญาต วางบุคคลใหม่ให้ขนาด แสง โทน และท่าทางกลมกลืน เก็บต้นฉบับแยกและระบุว่าเป็นภาพประกอบใหม่ ไม่ใช่ภาพเหตุการณ์จริง · [Ref Link](https://www.facebook.com/reel/1638739908032058/) |
| `/framedmemory` | จำลองภาพเก่าในกรอบ | ใช้ภาพครอบครัวต้นฉบับเป็นภาพในกรอบบนโต๊ะไม้ จัดแสงธรรมชาติ ขอบกรอบและของตกแต่งเรียบง่าย ไม่แก้ใบหน้าหรือเนื้อหาภายในภาพ · [Ref Link](https://www.facebook.com/reel/1638739908032058/) |

รายการเดิมที่ซ้ำ: `/restorephoto` ใช้แนวทาง Restore old photo; เติมสีใช้ Colorize ใน Photo Restoration ด้านบน ไม่เพิ่มรายการซ้ำ

#### Father & Child — ภาพพ่อและลูก

ที่มา: [คลิป Qi AI & Tech](https://www.facebook.com/reel/1432042415354400/) · 5 ชื่อในคลิป โดย `/restore` ใช้แนวทาง Restore old photo เดิม ไม่เพิ่มซ้ำ ตัวอย่างด้านล่างเขียนขึ้นใหม่ตามแนวคิด ไม่ใช่ Prompt เต็มที่แจกทาง DM

| ชื่อ | นิยาม | Prompt ตัวอย่าง |
|---|---|---|
| `/grownup` | ภาพจำลองลูกตอนโต | ใช้ภาพอ้างอิงวัยเด็ก สร้างภาพจำลองเมื่อโตเป็นผู้ใหญ่ตามอายุที่ระบุ คงเอกลักษณ์ใบหน้าและลักษณะเด่น ระบุผลลัพธ์ว่าเป็นการคาดภาพ ไม่ใช่ภาพจริง · [Ref Link](https://www.facebook.com/reel/1432042415354400/) |
| `/fathersdaycard` | การ์ดวันพ่อ | สร้างการ์ดวันพ่อจากภาพพ่อที่แนบ จัดโทนอบอุ่นและพื้นที่ข้อความ ใช้คำอวยพรที่ผู้ใช้ระบุ ตรวจคำภาษาไทยให้ถูกต้อง ไม่เปลี่ยนใบหน้า · [Ref Link](https://www.facebook.com/reel/1432042415354400/) |
| `/withdad` | ภาพคู่พ่อและลูก | นำรูปพ่อและรูปลูกที่ได้รับอนุญาตมาจัดเป็นภาพคู่สมมติ ท่าทางธรรมชาติ แสงและขนาดกลมกลืน คงลักษณะบุคคล ระบุว่าเป็นภาพประกอบใหม่ · [Ref Link](https://www.facebook.com/reel/1432042415354400/) |
| `/childhood` | ภาพความทรงจำวัยเด็กกับพ่อ | ใช้รูปพ่อและภาพเด็กอ้างอิง สร้างฉากความทรงจำ เช่น เด็กนั่งบนบ่าพ่ออย่างปลอดภัย แสงอบอุ่น คงใบหน้าและวัยตามต้นฉบับ ระบุว่าฉากเป็นภาพจำลอง · [Ref Link](https://www.facebook.com/reel/1432042415354400/) |

### Creative Concept

ที่มา: [คลิป Qi AI & Tech](https://www.facebook.com/reel/1884911455806141/) · ตัวอย่าง Prompt เขียนใหม่ ไม่ใช่ชุดแจกทาง DM

| ชื่อ | นิยาม | Prompt ตัวอย่าง |
|---|---|---|
| `/bts` | จำลองเบื้องหลังการถ่ายทำ | ใช้ภาพต้นแบบสร้างฉากสมมติแบบเบื้องหลังงานถ่ายทำ เห็นกล้อง ไฟ และทีมงานในฉากที่จัดขึ้นตามบริบท คงบุคคลหลัก ไม่อ้างว่าเกิดขึ้นจริง · [Ref Link](https://www.facebook.com/reel/1884911455806141/) |
| `/adcreative` | ภาพโฆษณาครีเอทีฟ | จัดภาพสินค้าอ้างอิงเป็นโฆษณา โฟกัสตัวสินค้า พื้นที่ข้อความและแสงสตูดิโอ คงรูปทรง ฉลากและ CI ใช้ข้อความที่ได้รับอนุมัติ ไม่แต่งคุณสมบัติสินค้า · [Ref Link](https://www.facebook.com/reel/1884911455806141/) |
| `/impossibleangle` | มุมกล้องเหนือจริง | สร้างภาพอ้างอิงจากมุมกล้องที่จินตนาการ เช่น มุมจากภายในหรือมุมลอยสูง ระบุว่าเป็นภาพสร้างสรรค์ ไม่ใช้เป็นหลักฐานโครงสร้างจริง · [Ref Link](https://www.facebook.com/reel/1884911455806141/) |
| `/surreal` | ภาพเหนือจริง | สร้างงานภาพเหนือจริงจากหัวเรื่องอ้างอิง ผสมสภาพแวดล้อมที่เป็นไปไม่ได้ด้วยแสงและองค์ประกอบสอดคล้องกัน ให้คงจุดเด่นที่ระบุ · [Ref Link](https://www.facebook.com/reel/1884911455806141/) |

รายการเดิมที่ซ้ำ: `/explodeview` ใช้แนวทาง `/layers` ด้านบน ไม่เพิ่มรายการซ้ำ

#### Editorial & Fantasy — ภาพแฟชั่นและจินตนาการ

ที่มา: [คลิป NextGen AI Media](https://www.facebook.com/reel/1412586288596922/) · ชื่อแบบตามที่แสดงในคลิป ตัวอย่าง Prompt เขียนใหม่ ไม่ใช่คำสั่งระบบที่ยืนยันแล้วหรือ Prompt เต็มของเจ้าของคลิป

| ชื่อ | นิยาม | Prompt ตัวอย่าง |
|---|---|---|
| `/ViralDoublexposure` | ภาพซ้อนสองชั้น | สร้างภาพ double exposure จากภาพบุคคลที่แนบและฉากที่ระบุ ผสานเงาร่างกับวิวเมืองหรือธรรมชาติด้วยแสงสีต่อเนื่อง ใบหน้าหลักยังชัดและเป็นคนเดิม · [Ref Link](https://www.facebook.com/reel/1412586288596922/) |
| `/PaparazziEditorial` | ภาพสตรีทแบบ editorial | สร้างภาพบุคคลในสไตล์ street editorial แสงธรรมชาติหรือแฟลช ท่าทางแคนดิด พื้นหลังมีมิติ คงใบหน้าและโครงสร้างเดิม ใช้เป็นภาพจัดฉากสมมติ ไม่อ้างว่าเป็นข่าวหรือภาพแอบถ่ายจริง · [Ref Link](https://www.facebook.com/reel/1412586288596922/) |
| `/microworld` | โลกจิ๋ว | เปลี่ยนฉากภาพอ้างอิงเป็นโลกจำลองขนาดเล็ก เพิ่มคนจิ๋วและองค์ประกอบ miniature อย่างมีสัดส่วน แสงและเงากลมกลืน คงตัวบุคคลหลักไว้ · [Ref Link](https://www.facebook.com/reel/1412586288596922/) |
| `/zerogravityeditorial` | แฟชั่นไร้แรงโน้มถ่วง | สร้างฉากแฟชั่นเหนือจริงที่ตัวแบบและพร็อพลอยตัวอย่างนุ่มนวล ใช้แสงและองค์ประกอบภาพ editorial คงรูปร่างใบหน้าของคนต้นแบบ ระบุเป็นภาพสร้างสรรค์ · [Ref Link](https://www.facebook.com/reel/1412586288596922/) |

### Visual Try-On & Interior

ที่มา: [คลิป Qi AI & Tech](https://www.facebook.com/reel/1482002963819994/) · ตัวอย่าง Prompt เขียนใหม่ ไม่ใช่ชุดแจกทาง DM

| ชื่อ | นิยาม | Prompt ตัวอย่าง |
|---|---|---|
| `/repaint` | ลองสีผนังห้อง | ใช้ภาพห้องต้นแบบ สร้างภาพเปรียบเทียบสีผนัง 3 สีที่ระบุ เปลี่ยนเฉพาะผนัง คงเฟอร์นิเจอร์ แสงและมุมกล้องเดิม สีภาพเป็นการจำลอง · [Ref Link](https://www.facebook.com/reel/1482002963819994/) |
| `/glasses` | จำลองการลองแว่น | ใช้ภาพคนต้นแบบ ลองกรอบแว่นและสีเลนส์ที่ระบุ คงใบหน้า มุมกล้องและแสง ตรวจความพอดีจากขนาดกรอบจริงก่อนซื้อ · [Ref Link](https://www.facebook.com/reel/1482002963819994/) |
| `/tvsize` | จำลองขนาดทีวี | จำลองทีวีหลายขนาดในภาพห้องเดียวกัน ใช้ความกว้างผนังที่วัดจริงและขนาดรุ่นทีวีเป็นสัดส่วนอ้างอิง ถ้าไม่มีขนาด ให้ระบุว่าเป็นภาพคร่าว ๆ · [Ref Link](https://www.facebook.com/reel/1482002963819994/) |
| `/furnish` | ตกแต่งห้องจำลอง | ออกแบบห้องจากภาพจริงตามสไตล์ที่ระบุ เช่น โมเดิร์น จีน ไทย หรือหรูโทนทอง คงประตู หน้าต่าง และโครงสร้างเดิม ใช้ขนาดห้องจริงประกอบก่อนซื้อเฟอร์นิเจอร์ · [Ref Link](https://www.facebook.com/reel/1482002963819994/) |

### Fashion Styling

ที่มา: [คลิป Qi AI & Tech](https://www.facebook.com/reel/968189716361749/) · ตัวอย่าง Prompt เขียนใหม่ ไม่ใช่ชุดแจกทาง DM

| ชื่อ | นิยาม | Prompt ตัวอย่าง |
|---|---|---|
| `/outfitcheck` | วิเคราะห์และทดลองชุด | ใช้ภาพชุดต้นแบบ แสดงทางเลือกเสื้อผ้า 3 ลุค ตามโอกาสและโทนที่ผู้ใช้ระบุ คงตัวบุคคล แนะนำจากสัดส่วนเสื้อผ้า ไม่ตัดสินรูปร่าง · [Ref Link](https://www.facebook.com/reel/968189716361749/) |
| `/personalcolor` | ลองชุดโทนสีส่วนตัว | จำลองผ้าหรือเสื้อหลายสีข้างใบหน้าในแสงเดียวกัน คงสีผิวเดิม จัดภาพเทียบกัน ระบุว่าเป็นการลองสีจากภาพ ไม่ใช่ผลวิเคราะห์สีผิวแม่นยำ · [Ref Link](https://www.facebook.com/reel/968189716361749/) |
| `/bagflatlay` | จัดภาพกระเป๋าแบบ flat lay | ใช้ภาพกระเป๋าและของที่ระบุ จัดวางมุมเหนือศีรษะบนพื้นหลังเรียบ แสงอ่อน คงรายละเอียดและตราสินค้าที่มีจริง · [Ref Link](https://www.facebook.com/reel/968189716361749/) |
| `/lookbook` | ภาพชุดแฟชั่นหลายลุค | สร้าง lookbook หลายเฟรม เปลี่ยนชุดตามที่ระบุ คงใบหน้า รูปร่าง แสง และธีมเดียวกัน จัดภาพให้เปรียบเทียบเสื้อผ้าได้ · [Ref Link](https://www.facebook.com/reel/968189716361749/) |
| `/makeuplook` | จำลองลุคแต่งหน้า | ใช้ภาพใบหน้าที่แนบ ลองการแต่งหน้าสามโทนที่ระบุ คงลักษณะใบหน้าและสีผิว ไม่เปลี่ยนรูปร่างหรือผิวเกินคำขอ · [Ref Link](https://www.facebook.com/reel/968189716361749/) |

รายการเดิมที่ซ้ำ: `/magcover` ใช้แนวทาง `/magazinecover` ด้านบน ไม่เพิ่มแถวซ้ำ

### Product Marketing — ภาพนำเสนอสินค้า

ที่มา: [NextGen AI Media — UGC Master](https://www.facebook.com/reel/2380756502712047/) · [NextGen AI Media — ภาพสินค้า](https://www.facebook.com/reel/1748854886847945/) · Prompt ตัวอย่างเขียนใหม่ ไม่ใช่คำสั่งระบบที่ยืนยันแล้ว รวมชื่อ `/ugcmaster` และ `/ugcpro` เป็นแนวทางเดียว

| ชื่อ | นิยาม | Prompt ตัวอย่าง |
|---|---|---|
| `/ugcmaster · /ugcpro` | ภาพพรีเซนเตอร์สินค้า AI | สร้างภาพโฆษณาแบบ UGC จำลอง โดยใช้ภาพสินค้าต้นฉบับและพรีเซนเตอร์สมมติหรือบุคคลที่ยินยอม คงฉลาก รูปร่างและขนาดสินค้า ให้เห็นชัดว่าเป็นภาพโฆษณาที่สร้างด้วย AI ไม่อ้างว่าพรีเซนเตอร์เคยใช้หรือรับรองสินค้า · [Ref Link](https://www.facebook.com/reel/2380756502712047/) |
| `/selfie` | ภาพเซลฟี่นำเสนอสินค้า | สร้างภาพจำลองพรีเซนเตอร์ถือสินค้าด้วยมุมเซลฟี่ธรรมชาติ ใช้ฉากและแสงสมจริง คงรายละเอียดบรรจุภัณฑ์ ใช้ข้อความเปิดเผยว่าเป็นภาพ AI ไม่ทำเป็นรีวิวลูกค้าจริง · [Ref Link](https://www.facebook.com/reel/1748854886847945/) |
| `/infographic` | อินโฟกราฟิกสินค้า | จัดภาพสินค้าที่มีสิทธิ์ใช้เป็นอินโฟกราฟิก แสดงเฉพาะข้อมูลผลิตภัณฑ์ วิธีใช้ ข้อควรระวัง และข้อความตามเอกสารที่ผู้ใช้ยืนยัน ตรวจตัวสะกดและตัวเลขก่อนเผยแพร่ ไม่คิดคำกล่าวอ้างหรือผลลัพธ์เอง · [Ref Link](https://www.facebook.com/reel/1748854886847945/) |
| `/illustration` | ภาพสินค้าแนว Illustration | จัดองค์ประกอบสินค้าให้เด่นด้วยรูปทรง แสง สีและกราฟิกที่สอดคล้อง CI ต้นฉบับ คงรูปร่าง ฉลาก และชื่อสินค้าจริง ไม่เติมสรรพคุณหรือส่วนประกอบที่ไม่ได้ยืนยัน · [Ref Link](https://www.facebook.com/reel/1748854886847945/) |

#### Seasonal Campaigns — โปรโมชันตามเทศกาล

ที่มา: [คลิป NextGen AI Media](https://www.facebook.com/reel/1666086581669205/) · ตัวอย่าง Prompt เขียนใหม่ ไม่ใช่คำสั่งระบบที่ยืนยันแล้ว

| ชื่อ | นิยาม | Prompt ตัวอย่าง |
|---|---|---|
| `/newyearsale` | โปสเตอร์โปรโมชันปีใหม่ | ออกแบบภาพสินค้าธีมปีใหม่ ใช้สีและลวดลายตาม CI ให้สินค้าเด่น ใช้ปี ราคา ส่วนลด วันสิ้นสุด และเงื่อนไขที่ผู้ใช้ยืนยันเท่านั้น เว้นช่องข้อมูลที่ขาด · [Ref Link](https://www.facebook.com/reel/1666086581669205/) |
| `/newyeargift` | ภาพแนะนำของขวัญปีใหม่ | วางสินค้าต้นแบบในฉากของขวัญปีใหม่ ริบบิ้นและแสงอบอุ่น คงฉลากและขนาดจริง ใช้ข้อความที่ได้รับอนุมัติ ไม่สื่อว่ามีของแถมหากไม่ได้ยืนยัน · [Ref Link](https://www.facebook.com/reel/1666086581669205/) |
| `/doubledaysale` | โปสเตอร์แคมเปญวันเลขคู่ | ออกแบบภาพโปรโมชัน 9.9/10.10/11.11/12.12 ตามวันที่ผู้ใช้ระบุ ตัวเลขและข้อเสนออ่านง่าย คง CI และฉลาก ห้ามสร้างราคาเดิม ส่วนลด ส่งฟรี หรือเงื่อนไขที่ไม่มีข้อมูล · [Ref Link](https://www.facebook.com/reel/1666086581669205/) |
| `/christmassale` | โปสเตอร์โปรโมชันคริสต์มาส | สร้างภาพโฆษณาธีมคริสต์มาส ใช้ต้นคริสต์มาส ของขวัญ แสงเทศกาลตาม CI โดยไม่เปลี่ยนสินค้า ใช้ราคาและคำกล่าวอ้างเฉพาะที่ผู้ใช้ยืนยัน · [Ref Link](https://www.facebook.com/reel/1666086581669205/) |

<a id="learning-prompts"></a>
## Learning & Visualization — สื่อการเรียนรู้และ Prompt

- [Illustrate](https://github.com/boraiks/illustrate) — **Skill อ้างอิง · MIT · ยังไม่ติดตั้ง** สร้างภาพตัดขวาง 3D แบบโต้ตอบของเครื่องจักร สิ่งของหรือกายวิภาคใน HTML ไฟล์เดียว เปิดออฟไลน์ได้ หมุนโมเดล เลื่อนระดับการตัดขวาง ดูป้ายกำกับและขั้นตอน ใช้ Python 3 และ Chrome/Edge สำหรับตรวจภาพตามคู่มือ; ทดสอบกับ Claude Code เป็นหลัก ใช้เพื่อการเรียนรู้ ไม่ใช่แบบวิศวกรรมหรือการแพทย์ที่รับรองแล้ว · [SKILL.md](https://github.com/boraiks/illustrate/blob/main/SKILL.md) · [ตัวอย่าง](https://boraiks.github.io/illustrate/) · [Ref Link](https://youtube.com/shorts/NsTVjdCbK00?si=q2iXy1LvQAx9rxP8)

### Prompt สำหรับเรียนรู้

**อ้างอิง Prompt ไม่ใช่ Skill ที่ติดตั้ง** · ที่มา [ลี่ลองให้ — Your Tech Mate](https://www.facebook.com/reel/2200478564235643/) · ตัวอย่าง Prompt เขียนขึ้นใหม่ ไม่รับรองว่าจะเรียนเร็วขึ้นตามตัวเลขที่คลิปกล่าว

- `/interactivevisualizelearning` — เรียนรู้ด้วยภาพและตัวควบคุมแบบโต้ตอบ : อธิบาย [หัวข้อ] ตามระดับของผู้เรียน ทำภาพแผนผังหรือแบบจำลองที่ปรับตัวแปรได้ แสดงผลและเหตุผลเมื่อเปลี่ยนค่า แยกสมมติฐานจากข้อเท็จจริง ปิดด้วยคำถามทบทวน 3 ข้อ และเฉลยเมื่อผู้เรียนตอบ
- `/quizme` — สร้างข้อสอบฝึกทำ: สร้างแบบทดสอบจาก [บทเรียน] ตามระดับผู้เรียนและจำนวนข้อที่ระบุ ให้ตอบก่อนเฉลยพร้อมอธิบายเหตุผล · [Ref Link](https://www.facebook.com/reel/1832100574611038/?fs=e&fs=e)
- `/stickynote` — สรุปโน้ตช่วยจำ: สรุป [เนื้อหา] เป็นโน้ตสั้นแยกประเด็นสำคัญ คำจำกัดความ และตัวอย่าง ไม่ใส่ข้อมูลเกินต้นฉบับ · [Ref Link](https://www.facebook.com/reel/1832100574611038/?fs=e&fs=e)
- `/questionpredictor` — คาดแนวข้อสอบ: จาก [ขอบเขตบทเรียน/ตัวอย่างข้อสอบที่ได้รับอนุญาต] สร้างแนวคำถามฝึกและเหตุผลที่ควรทบทวน ไม่อ้างว่าทำนายข้อสอบจริงได้ · [Ref Link](https://www.facebook.com/reel/1832100574611038/?fs=e&fs=e)
- `/storymode` — อธิบายเป็นเรื่องเล่า: เปลี่ยน [หัวข้อ] เป็นเรื่องสั้นที่จำง่าย โดยแยกการเปรียบเทียบออกจากข้อเท็จจริงและตรวจความถูกต้อง · [Ref Link](https://www.facebook.com/reel/1832100574611038/?fs=e&fs=e)
- `/studyguide` — แผนอ่านหนังสือ: จัดแผนตาม [วิชา/หัวข้อ/วันสอบ/เวลาว่าง] แบ่งเป้าหมายย่อย เวลาทบทวนและแบบทดสอบสั้น ปรับตามผลการเรียน · [Ref Link](https://www.facebook.com/reel/1832100574611038/?fs=e&fs=e)
- `/blueprint` (มีใน [Image Prompt Recipes](#image-prompt-recipes) แล้ว) — ประยุกต์กับการเรียนรู้โดยขอแผนภาพขั้นตอน เช่น คู่มือประกอบคอมพิวเตอร์ ใช้ต้นฉบับที่เชื่อถือได้และตรวจข้อความกับลำดับขั้นตอนก่อนนำไปสอน

<a id="api-integration"></a>
## API & Integration — ค้นหา API สำหรับพัฒนาฟีเจอร์

- [Public APIs](https://github.com/public-apis/public-apis) — **ยืนยันว่าตรงกับคลิป · อ้างอิง ไม่ใช่ Skill ที่ติดตั้ง** สารบัญ API สาธารณะที่ชุมชนรวบรวมแยกหมวด เช่น สภาพอากาศ แผนที่ ข้อมูลเปิด ข่าว สกุลเงิน และเครื่องมือพัฒนา มีตาราง Auth, HTTPS และ CORS รวมถึงรายการ MCP Servers แยกต่างหาก. [คลิป Readme 1st TH — AI ฟรี EP.6](https://www.youtube.com/shorts/OAg8iUGscpk) และลิงก์จากผู้สร้างที่ผู้ใช้ยืนยัน · ตรวจต้นทาง 27 ธ.ค. 2569.
- **วิธีใช้กับ Claude Code / Codex:** ค้น API ตามความต้องการในสารบัญ จากนั้นเปิดเอกสารทางการของเจ้าของ API ตรวจ endpoint, auth, โควตา, ราคา, license/สิทธิ์เชิงพาณิชย์, HTTPS/CORS และข้อมูลที่ส่งออก. เลือก API เท่าที่จำเป็น ระบุ timeout, rate limit, error handling และ fallback ใน spec แล้วทดสอบด้วยข้อมูลจำลองก่อนเชื่อมจริง.
- **ข้อควรระวัง:** คลังรวมรายการไม่ใช่ผู้ให้บริการ API และสัญญาอนุญาตของ repo ไม่ครอบคลุมบริการภายนอกทั้งหมด; No auth ไม่ได้แปลว่าไม่จำกัดหรือใช้ในเชิงพาณิชย์ได้ทุกกรณี. จำนวนรายการและเงื่อนไขเปลี่ยนได้ ห้ามฝัง API keys ใน frontend หรือ Git, ส่งข้อมูลบริษัท/ลูกค้าออกภายนอก หรือเปิด MCP โดยไม่ตรวจสิทธิ์และได้รับอนุมัติที่เกี่ยวข้อง.
- เก็บลิงก์ต้นทางเพื่ออัปเดตง่าย ไม่คัดลอกรายการ API ทั้งหมด ไม่เรียก endpoint หรือเปิดบริการจากคลังนี้ และไม่เปลี่ยนโปรเจกต์อื่น.

<a id="spec-driven-development"></a>
## Spec-Driven Development (SDD) — พัฒนาจากข้อกำหนดก่อนเขียนโค้ด

ที่มา: [Yo Lets AI — สรุป SDD](https://www.youtube.com/shorts/Lu6MnzUFfVA) · [ไฟล์ประกอบคอร์ส DeepLearning.AI × JetBrains](https://github.com/https-deeplearning-ai/sc-spec-driven-development-files) · [หน้าคอร์ส](https://www.deeplearning.ai/short-courses/spec-driven-development-with-coding-agents/) · ตรวจต้นทาง 27 ธ.ค. 2569 · **อ้างอิง ไม่ได้ติดตั้ง**

SDD เป็นวิธีทำงาน ไม่ใช่ SKILL.md เดี่ยว: ให้ Agent และเจ้าของโปรเจกต์ตกลงเรื่องเป้าหมาย ขอบเขต ข้อกำหนด และเกณฑ์ยอมรับก่อนเริ่มแก้โค้ด แล้วเก็บไว้ใน repo เพื่อส่งต่องานข้าม session หรือข้าม Agent ได้โดยไม่ต้องเดาจากแชตเดิม.

### Workflow ที่นำไปปรับใช้ได้

1. ระบุข้อตกลงโปรเจกต์ เช่น mission.md (เป้าหมาย), tech-stack.md (เทคโนโลยีและข้อจำกัด), roadmap.md (ลำดับงาน); ใช้เอกสารเดิม เช่น GDD, URS หรือ AGENTS.md ถ้ามีอยู่แล้ว ไม่สร้างสำเนาที่ขัดกัน.
2. เลือกหนึ่งฟีเจอร์หรือการเปลี่ยนแปลงต่อรอบ: ระบุ requirements, สิ่งที่ไม่ทำ, แผน, acceptance criteria/validation และให้เจ้าของยืนยันประเด็นที่ยังไม่ชัด.
3. ลงมือเป็นขั้นเล็กใน branch หรือ worktree ที่เหมาะสม; ให้ Claude Code/Codex อ่านสเปกและข้อกำหนดเดิมก่อนเริ่ม, ทดสอบตามเกณฑ์ที่บันทึกไว้, เก็บหลักฐานผลผ่าน/ไม่ผ่าน ตรวจ diff และ review ก่อน merge ตามสิทธิ์และกติกา repo.
4. อัปเดต roadmap และสเปกเมื่อเป้าหมายเปลี่ยน; แยกบทเรียนที่ใช้ซ้ำเป็น Skill ผ่าน Task Observer หลังทบทวน ไม่เก็บข้อมูลลับหรือเปลี่ยนขอบเขตงานเอง.

| เครื่องมือ | นิยามและเวลาที่ใช้ | สถานะ |
|---|---|---|
| [GitHub Spec Kit](https://github.com/github/spec-kit) | ชุด CLI, workflow และสกิลสำหรับ constitution, specification, plan, tasks, implementation และตรวจผล; เหมาะกับการกำหนดกระบวนการและหลักฐานชัดเจน | อ้างอิง ยังไม่ติดตั้ง · [Ref Link](https://www.youtube.com/shorts/Lu6MnzUFfVA) |
| [OpenSpec](https://github.com/Fission-AI/OpenSpec) | ชุด CLI และสกิลทำ specification แบบแบ่งราย change พร้อม proposal, specs, design และ tasks; ปรับแผนได้ก่อนลงมือและจัดเก็บการเปลี่ยนแปลงหลังตรวจเสร็จ | อ้างอิง ยังไม่ติดตั้ง · [Ref Link](https://www.youtube.com/shorts/Lu6MnzUFfVA) |
| [Six-Document Planning Workflow](https://joojhome-ai.vercel.app/reels/six-docs/) | ก่อนเริ่มทำเว็บ ให้ร่าง PRD (ฟีเจอร์และเกณฑ์ตรวจรับ), Technical Requirements (เทคโนโลยีและเหตุผล), App Flow (เส้นทางผู้ใช้และกรณีผิดพลาด), Design Brief (สี ฟอนต์ เลย์เอาต์), Backend Schema (ข้อมูลและสิทธิ์), Implementation Plan (แผนลำดับงานและเกณฑ์เสร็จ) | แนวทาง Spec-Driven Development อ้างอิง · ติดป้ายข้อสมมติที่ต้องถามเจ้าของ ตรวจเอกสารให้สอดคล้องและอนุมัติก่อนเขียนโค้ด · [คลิปต้นทาง](https://www.facebook.com/reel/1459407955797344/) |
| [shadcn/improve](https://github.com/shadcn/improve) | ให้โมเดลวิเคราะห์ codebase และสร้างแผน Markdown ใน plans/ พร้อมเกณฑ์ตรวจสอบและเงื่อนไขหยุด ส่งต่อให้ Agent อื่นดำเนินงาน; แยกการวางแผนจากการแก้โค้ด อนุมัติก่อน execute หรือสร้าง Issue | อ้างอิง · ยังไม่ติดตั้ง · [คู่มือ](https://github.com/shadcn/improve/blob/main/skills/improve/SKILL.md) · [Ref Link](https://www.facebook.com/share/r/19nncXFCNx/) |

**แนะนำสำหรับ WRS Skill Hub:** เลือกเพียงหนึ่ง framework ต่อโปรเจกต์ ไม่ลงทั้งสองพร้อมกันโดยไม่มีเหตุผล; งานใหม่/งานที่ต้อง trace ข้อกำหนดชัดใช้ Spec Kit เป็นตัวเลือก, งานเดิมที่ปรับทีละฟีเจอร์พิจารณา OpenSpec. ใช้ร่วมกับ Matt Pocock Skills/Superpowers สำหรับแตกงานและ TDD, Task Observer สำหรับบทเรียน, Impeccable เฉพาะงาน UI, Release Preflight ก่อนปล่อย. ไม่แทนการอนุมัติ QA หรือการประเมินความเสี่ยง และไม่ติดตั้ง CLI, scripts, MCP, hooks, telemetry หรือเปลี่ยนโปรเจกต์จากการเพิ่มรายการอ้างอิงนี้. ตรวจคู่มือเวอร์ชันล่าสุดของต้นทางก่อนทดลองบน repo สำรอง.

<a id="claude-code-playbook"></a>
## Claude Code 5.6 Playbook — แนวทางตั้งค่าและตรวจงาน

**อ้างอิงแนวทาง ไม่ใช่ปลั๊กอินหรือ SKILL.md** · คลิป [ลี่ลองให้ — Your Tech Mate](https://www.facebook.com/reel/3639119889597939/) แสดงบทความสองฉบับจาก Claude แต่ไม่ได้เผย Prompt ฉบับเต็มต่อสาธารณะ จึงไม่อ้างว่าเป็น Prompt เดียวกับในคลิป

- [Rethinking Claude Code best practices](https://claude.dev/blog/rethinking-claude-code-best-practices/) — ตรวจคำสั่งเก่าและกฎซ้ำซ้อน เก็บข้อกำหนดเฉพาะโปรเจกต์ไว้ใน CLAUDE.md/AGENTS.md ใช้ checks และ CI ที่วัดผลได้ จำกัดสิทธิ์และแยกงานเสี่ยงออกจาก production
- [Getting the most out of Opus 5.6](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/) — บอกเป้าหมายและเกณฑ์ผ่านให้ชัด ส่งภาพอ้างอิงที่มีสิทธิ์ กำหนดขอบเขตและงบเวลาทดสอบ ตรวจผลจริงก่อนรายงาน และรับ feedback เป็นรอบ
- ใช้เป็นคู่มือประกอบ Core Skills; ตรวจแบบ read-only ก่อน แล้วเสนอรายการแก้ไขให้เจ้าของอนุมัติ ไม่เปลี่ยนสิทธิ์, hooks, CI, การตั้งค่า global หรือ repo อื่นอัตโนมัติ

| รายการ | นิยาม | แหล่งอ้างอิง |
|---|---|---|
| **Claude 5.6 JSON Compatibility Checklist** | ตรวจความเข้ากันได้ของ JSON/Structured Outputs เมื่อเปลี่ยนรุ่นโมเดล ไม่ใช่ Skill ที่ติดตั้ง | [Sonnet 5.6 Migration Guide](https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide) · [Structured Outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs) · [คลิป HowsThisThing](https://www.youtube.com/shorts/By61X6LbsuQ) |

- ใช้ SDK รุ่นที่รองรับโมเดลและ `output_config.format` แบบ JSON Schema; ตรวจ schema ที่รองรับ และอนุญาต `null` สำหรับข้อมูลที่อาจขาด
- ตรวจ `stop_reason` ก่อนใช้ JSON: รับผลเมื่อ `end_turn` และเรียกเครื่องมือเฉพาะเมื่อ `tool_use`; หาก `schema_enforcement_failed` ให้ทิ้งผลและลองใหม่แบบจำกัดจำนวน
- อ่าน JSON จาก `text` block สุดท้ายเมื่อใช้ Structured Outputs แบบดิบ อ่านค่าโดยชื่อ key ไม่พึ่งลำดับ field; ตรวจชนิดและข้อมูลบังคับด้วย validator และจัดการ parse error
- เมื่อใช้ streaming ให้ไม่เรียกเครื่องมือจนได้รับ `content_block_stop`; ทดสอบกรณี JSON ผิดรูป ข้อมูลขาด การตอบถูกตัด และ tool call ไม่ครบใน staging ก่อนเปลี่ยน production

*ตรวจคู่มือ 29 ธ.ค. 2569; รายการนี้เป็นแนวทางสำหรับ integration/API ไม่ใช่การอัปเกรดโมเดลหรือแก้โปรเจกต์โดยอัตโนมัติ*

<a id="reel-toolkit"></a>
## Agent Toolkit — จากคลิป 26 ธ.ค. 2569

สถานะทั้งหมด: **อ้างอิง ไม่ได้ติดตั้ง** · เก็บลิงก์ต้นทางเพื่ออัปเดตง่าย ไม่เปิด hooks, proxy, MCP, บัญชี หรือ Cloud Sync อัตโนมัติ และไม่เปลี่ยนการตั้งค่าของโปรเจกต์จริง

### พัฒนาและจัดทีม Agent

| ชื่อ | นิยาม | ประเภทและข้อควรระวัง |
|---|---|---|
| [Agency Agents](https://github.com/msitarzewski/agency-agents) | บทบาทผู้เชี่ยวชาญหลายฝ่าย | ชุด Agent profiles · [Ref Link](https://www.facebook.com/reel/1630937184985779/) |
| [Agent-Native](https://github.com/BuilderIO/agent-native) | Framework TypeScript/React ให้ UI และ AI Agent ใช้ Action, Data และ State ร่วมกัน กำหนดสิทธิ์และตรวจข้อมูลก่อนดำเนินการ; เหมาะศึกษาต้นแบบแอปที่ Agent ใช้งานได้ | อ้างอิง · ยังไม่ติดตั้ง · [คู่มือ](https://www.agent-native.com/docs/key-concepts/) · [Ref Link](https://www.facebook.com/share/r/1FczbzMT4V/) |
| [Agent Skills](https://github.com/addyosmani/agent-skills) | วงจร spec/plan/build/test/review/ship | ชุด Skills · รอยืนยันตัวในคลิป |
| [Hermes Agent](https://github.com/NousResearch/hermes-agent) | Agent แบบ Open Source จาก Nous Research มี memory, skills และ Computer Use สำหรับควบคุมหน้าจอ เมาส์ และคีย์บอร์ดบน Windows, macOS, Linux | Agent runtime / เครื่องมือ · อ้างอิง ยังไม่ติดตั้ง · ค่าโมเดลขึ้นกับผู้ให้บริการ; ทดสอบในสภาพแวดล้อมแยก จำกัดสิทธิ์และเปิดการอนุมัติก่อนลงมือ · [Computer Use Docs](https://hermesagent.com/docs/user-guide/features/computer-use) · [คลิปโฟกัส AI](https://www.youtube.com/shorts/qQtWWj4UHzo) · [Ref Link · Computer Use](https://youtube.com/shorts/lj6BKvBr7PI?si=3wi8qbfj47CD7-sf) |
| [Skydive](https://help.openai.com/en/articles/20001745-using-skydive-on-mac-and-windows) | Desktop Agent ของ OpenAI ช่วยดูหน้าจอและรับเสียงหรือข้อความ เพื่อทำงานผ่าน UI บนคอมพิวเตอร์ | อ้างอิง ยังไม่ติดตั้ง · สิทธิ์การใช้งานขึ้นกับบัญชี ภูมิภาค OS และแพ็กเกจ; โปรโมชัน Plus สำหรับบัญชีที่เข้าเงื่อนไข 1 ชั่วโมง/สัปดาห์ ถึง 3 ม.ค. 2570 เวลา 01:00 น. ไทย ตรวจเงื่อนไขล่าสุดก่อนใช้ เปิดสิทธิ์เฉพาะงานที่อนุญาต · [Holiday promo](https://help.openai.com/en/articles/20001753-skydive-holiday-promo) · [คลิป Readme 1st TH](https://www.youtube.com/shorts/xp3_KDsDfl8) |
| [Opensky](https://github.com/opensky-desktop/opensky) | Desktop Agent โอเพนซอร์สอิสระสำหรับ Windows, Linux และ macOS Apple Silicon ใช้เสียงหรือข้อความควบคุม UI; เลือกโมเดล local หรือ cloud ได้ | อ้างอิง ยังไม่ติดตั้ง · ค่าโมเดล cloud ขึ้นกับผู้ให้บริการ; ตรวจ source, release, สิทธิ์หน้าจอ/ไมโครโฟนและปลายทางข้อมูลก่อนใช้; ทดลองในสภาพแวดล้อมแยกและอนุมัติการทำงานสำคัญ · [คลิป Readme 1st TH](https://www.youtube.com/shorts/xp3_KDsDfl8) |
| [ECC (Everything Claude Code)](https://github.com/affaan-m/ECC) | ชุด Agent Skills, agents, hooks, rules, MCP และแนวทางเพิ่มประสิทธิภาพงานโค้ด รองรับ Claude Code, Codex, Cursor และอื่น ๆ | ชุดสกิล/การตั้งค่า MIT · อ้างอิง ยังไม่ติดตั้ง · เลือกเฉพาะส่วนที่จำเป็น ตรวจ hooks, สิทธิ์ MCP และความซ้ำกับ Superpowers/Matt Pocock Skills ก่อนใช้ · [คลิป Readme 1st](https://www.youtube.com/shorts/hp9oBmHt-Tw) |
| [BMAD Method](https://github.com/bmad-code-org/BMAD-METHOD) | วางแผน ออกแบบ และทดสอบระบบงานใหญ่ | framework / skills |

### ประหยัดโควตาและจำบริบท

| ชื่อ | นิยาม | ประเภทและข้อควรระวัง |
|---|---|---|
| [Headroom](https://github.com/headroomlabs-ai/headroom) | บีบ logs และ tool outputs ก่อนเข้า LLM | เครื่องมือ proxy/SDK · ตรวจข้อมูลและ telemetry ก่อนใช้ |
| [Claude-Mem](https://github.com/thedotmack/claude-mem) | เก็บบทเรียนและบริบทข้าม session | plugin · ตรวจ hooks, retention, sync และ privacy |
| [token-optimizer](https://github.com/alexgreensh/token-optimizer) | วัด token และ context overhead ตรวจ cache, Skill และ MCP ที่ไม่จำเป็น | อ้างอิง ยังไม่ติดตั้ง · PolyForm Noncommercial 1.0.0; ตรวจเงื่อนไขสิทธิ์ธุรกิจขนาดเล็กและการใช้เชิงพาณิชย์ก่อนใช้ ไม่คัดลอกโค้ด · [คลิป Dotpan](https://www.facebook.com/reel/1747149056350697) |
| [squeez](https://github.com/claudioemmanuel/squeez) | ย่อผลลัพธ์คำสั่งและเครื่องมือก่อนส่งเข้า context ของ Agent CLI ด้วย hooks | อ้างอิง ยังไม่ติดตั้ง · เก็บ logs ต้นฉบับและข้อผิดพลาดให้ครบ ตรวจ hooks ก่อนเปิดใช้; ผลประหยัดแตกต่างกันตามงาน · [คลิป Dotpan](https://www.facebook.com/reel/1747149056350697) |
| [claude-code-router](https://github.com/musistudio/claude-code-router) | กำหนดเส้นทางคำขอไปยังโมเดลหรือผู้ให้บริการต่าง ๆ ตามประเภทงาน | อ้างอิง ยังไม่ติดตั้ง · ตรวจการจัดเก็บข้อมูลยืนยันตัวตน ปลายทางข้อมูล ค่าใช้จ่าย และนโยบายก่อนใช้งาน · [คลิป Dotpan](https://www.facebook.com/reel/1747149056350697) |

### AI Privacy & Security — ความเป็นส่วนตัวและการฝึกโมเดล

| รายการ | นิยาม | แหล่งอ้างอิง |
|---|---|---|
| **AI Privacy & Training Opt-out Checklist** | ตรวจการอนุญาตใช้แชทเพื่อฝึก AI บนมือถือสำหรับ ChatGPT, Gemini และ Claude; คู่มือ ไม่ใช่ Skill ติดตั้ง | [OpenAI](https://help.openai.com/th-th/articles/7730893-data-controls-in-chatgpt) · [Gemini iOS](https://support.google.com/gemini/answer/13278892?co=GENIE.Platform%3DiOS&hl=en) · [Gemini Android](https://support.google.com/gemini/answer/13278892?co=GENIE.Platform%3DAndroid&hl=en) · [Anthropic](https://privacy.claude.com/en/articles/12109829-how-do-i-change-my-model-improvement-privacy-settings) · [คลิป Bot Please Me](https://www.youtube.com/shorts/AJg9bJdDWpM) |
| **Snyk Agent Scan** | ตรวจความเสี่ยง Skill, MCP และ Agent configurations เช่น prompt injection และ supply chain; อ้างอิง ยังไม่ติดตั้ง · การสแกนอาจเปิด MCP หรือส่ง metadata และเนื้อหาไป API; ตรวจซอร์สแบบ static ก่อน และไม่ส่งข้อมูลจริงโดยไม่อนุมัติ | [ต้นทาง](https://github.com/snyk/agent-scan) · [คลิป Dotpan](https://www.facebook.com/reel/1747149056350697) |
| **NVIDIA SkillSpector** | ประเมินความเสี่ยงของ Skill ก่อนติดตั้งจากซอร์ส สิทธิ์ และพฤติกรรมที่น่าสงสัย; อ้างอิง ยังไม่ติดตั้ง · ตรวจผู้ให้บริการ LLM ที่ใช้วิเคราะห์ ตรวจซอร์สด้วยคนด้วย; คะแนนความเสี่ยงไม่ใช่หลักประกันความปลอดภัย | [ต้นทาง](https://github.com/NVIDIA/SkillSpector) · [คลิป Dotpan](https://www.facebook.com/reel/1747149056350697) |
| **DarkMoon** | แพลตฟอร์มประเมินความปลอดภัยแบบอัตโนมัติด้วย AI 50 agents; เครื่องมืออ้างอิง ไม่ติดตั้งหรือรัน · ใช้เฉพาะระบบที่มีสิทธิ์และขอบเขตอนุญาตเป็นลายลักษณ์อักษร ในสภาพแวดล้อมทดสอบแยก; ตรวจความเสี่ยงและสัญญาอนุญาต AGPL-3.0 ก่อนใช้ | [ต้นทาง](https://github.com/ASCIT31/Dark-Moon) · [คลิปต้นทาง](https://www.facebook.com/reel/2170280513584178/) |
| **OsintHunter 2.0** | เครื่องมือ OSINT แบบ Local-first สำหรับตรวจสอบแหล่งข้อมูลและหลักฐานภาพ/เอกสาร จัดความสัมพันธ์ข้อมูลและรายงาน | อ้างอิง ยังไม่ติดตั้ง · ใช้เฉพาะงานตรวจสอบที่มีสิทธิ์และวัตถุประสงค์ชัดเจน ไม่ใช้ติดตามบุคคล ละเมิดความเป็นส่วนตัวหรือรวบรวมข้อมูลเกินจำเป็น; ตรวจหลักฐานอย่างอิสระ | [ต้นทาง](https://github.com/letox4/OsintHunter) · [คลิปต้นทาง](https://www.facebook.com/reel/28776706685337016/) |
| **HexStrike AI** | MCP Server เชื่อม AI Agent กับเครื่องมือประเมินความปลอดภัยกว่า 150 รายการ | อ้างอิง ยังไม่ติดตั้งหรือรัน · ใช้เฉพาะระบบที่ได้รับอนุญาตเป็นลายลักษณ์อักษรและสภาพแวดล้อมทดสอบแยก; ไม่เปิดสิทธิ์ทำงานอัตโนมัติกับระบบจริง | [ต้นทาง](https://github.com/0x4m4/hexstrike-ai) · [คลิปต้นทาง](https://www.facebook.com/reel/1858399105717187/) |
| **CyberStrike** | เครื่องมือ AI สำหรับประเมินความปลอดภัยและจัดทำรายงานช่องโหว่ รองรับ Claude, GPT และ Gemini | อ้างอิง ยังไม่ติดตั้งหรือรัน · ใช้เฉพาะระบบที่ได้รับอนุญาตเป็นลายลักษณ์อักษรและสภาพแวดล้อมทดสอบแยก; ตรวจสิทธิ์ ขอบเขต และเงื่อนไข AGPL-3.0 ก่อนใช้ | [ต้นทาง](https://github.com/CyberStrikeus/CyberStrike) · [คลิปต้นทาง](https://www.facebook.com/reel/1472151821097416/) · [Ref Link](https://www.facebook.com/share/r/1V4hd1uuTZ/) |

- **ChatGPT:** Settings → Data Controls → ปิด Improve the model for everyone; ตรวจตัวเลือก Voice แยกหากมี
- **Gemini:** Settings → Data & privacy → History → ปิดตัวเลือกใช้ Chat content รวมข้อความและไฟล์แนบ และ Audio/Gemini Live หากบัญชีแสดงตัวเลือกเหล่านี้ ตรวจ Keep Activity/History ตามคู่มือและเวอร์ชันแอป
- **Claude:** Settings → Privacy → ปิด Help Improve our AI models

ตรวจการตั้งค่าจริงตามชนิดบัญชีและสิทธิ์องค์กร การปิดฝึกโมเดลไม่ใช่การลบประวัติหรือข้อมูลทันที; นโยบายการเก็บข้อมูลเพื่อความปลอดภัยและข้อยกเว้นเมื่อส่ง feedback อาจยังมีผล ไม่อัปโหลดข้อมูลลับหรือเปลี่ยนการตั้งค่าบัญชีจากคลังนี้ ตรวจคู่มือ 29 ธ.ค. 2569

### ทำความเข้าใจโค้ดและไดอะแกรม

| ชื่อ | นิยาม | ประเภทและข้อควรระวัง |
|---|---|---|
| [Graphify](https://github.com/Graphify-Labs/graphify) | สร้างกราฟความสัมพันธ์ของโค้ดและเอกสาร | skill/CLI · จำกัดขอบเขตไฟล์ |
| [Understand Anything](https://github.com/KnowifyLab/Understand-Anything) | สำรวจ codebase ผ่าน knowledge graph | plugin · ตรวจการส่งข้อมูลไป LLM |
| [Diagram Design](https://github.com/cathrynlavery/diagram-design) | ไดอะแกรม HTML/SVG ไฟล์เดียว แก้ไขได้ ตาม CI; ต้นทางระบุ 54 ประเภท (27 ธ.ค. 2569) | skill · อ้างอิง ยังไม่ติดตั้ง · [คลิป AiLearning by Jui](https://www.youtube.com/shorts/spdLH2ULBQs) ยืนยันตรงต้นทาง |
| [Gitingest](https://github.com/coderamp-labs/gitingest) | รวมโครงสร้างและเนื้อหาไฟล์ที่เลือกเป็นข้อความสำหรับ AI | เครื่องมือ CLI/เว็บ · อ้างอิง ไม่ได้ติดตั้ง · ใช้ CLI บนเครื่องสำหรับซอร์สที่ได้รับอนุญาต ตรวจไฟล์ลับก่อนส่งข้อมูล |
| [GitDiagram](https://github.com/ahmedkhaleel2004/gitdiagram) | สร้างไดอะแกรมสถาปัตยกรรมจากโครงสร้างและซอร์สของ Repo พร้อมลิงก์ไฟล์ | เครื่องมือเว็บ · อ้างอิง ไม่ได้ติดตั้ง · ตรวจความถูกต้องของผัง AI และไม่ส่งซอร์สที่เป็นความลับไปบริการภายนอก |
| [REA](https://github.com/morluto/rea) | อ้างอิงการวิเคราะห์ซอฟต์แวร์ที่ได้รับอนุญาต | เครื่องมือ · ใช้ Explain App Source สำหรับอ่านซอร์สที่ได้รับอนุญาต; ไม่ติดตั้งหรือเปิดใช้ REA |

ที่มา Gitingest และ GitDiagram: [คลิป Readme 1st](https://www.facebook.com/reel/2035669021049458/) · ตรวจต้นทาง 29 ธ.ค. 2569 · เครื่องมืออ้างอิงทั้งคู่ ไม่ใช่สกิลที่ติดตั้งแล้ว; เว็บ [Gitingest](https://gitingest.com/) และ [GitDiagram](https://gitdiagram.com/) ใช้กับ Repo สาธารณะที่มีสิทธิ์อ่าน ไม่ให้สิทธิ์ Repo ส่วนตัวหรือส่งข้อมูลลับโดยอัตโนมัติ.

**แนวทางเรียก Diagram Design:** ระบุหัวข้อ ประเภทผัง (เช่น flowchart/architecture/sequence) ข้อมูลที่ต้องแสดง กลุ่มผู้อ่าน สัดส่วนภาพ จุดเน้น และรูปแบบส่งมอบ (HTML/SVG หรือ PNG ตามความต้องการ) ตรวจความถูกต้องของรายละเอียดและการอ่านบนมือถือก่อนส่งออก ไม่ใช่คำสั่ง ChatGPT ระบบ; ใช้ `/diagram-design` เมื่อ Agent ที่รองรับติดตั้งและเปิดใช้งานแล้ว.

### ค้นคว้าและจัดหมวดข้อมูล

| ชื่อ | นิยาม | ประเภทและข้อควรระวัง |
|---|---|---|
| [Last 30 Days](https://github.com/mvanhorn/last30days-skill) | สรุปข้อมูลและกระแสจาก 30 วันล่าสุด | skill · ตรวจแหล่งและวันที่ |
| [Agent Reach](https://github.com/Panniantong/Agent-Reach) | ค้นและอ่านเนื้อหาสาธารณะที่เข้าถึงได้ | CLI · ไม่ข้ามสิทธิ์หรือส่ง credentials |
| [Laya](https://github.com/NandhaKishorM/laya) | จัดประเภทข้อความ ให้คะแนน หรือตัดสินแบบ yes/no | decision engine · ทดสอบกับข้อมูลจำลองก่อน |
| [Day Trader Skill](https://github.com/Jakeschincariol/day-trader-skill) | ชุด 11 Skills สำหรับค้นคว้าหุ้น ข่าว งบการเงิน การแจ้งเตือนราคา การวางแผน การจำลองย้อนหลัง และการประเมินความเสี่ยง (Finance/Trading) | อ้างอิงสำหรับศึกษาและ paper trading เท่านั้น · ไม่ติดตั้ง ไม่เชื่อมโบรกเกอร์หรือส่งคำสั่งซื้อขายจริง; ผลย้อนหลังไม่รับประกันผลในอนาคต · [คลิปต้นทาง](https://www.facebook.com/reel/1900408511132743/) |

### สร้างสื่อและ UI

| ชื่อ | นิยาม | ประเภทและข้อควรระวัง |
|---|---|---|
| [VoiceStudio](https://github.com/debpalash/VoiceStudio) | สร้างเสียงพูดและถอดเสียงบนเครื่อง | แอป · ใช้เสียงที่ได้รับความยินยอมและตรวจสิทธิ์โมเดล |
| [Earshot](https://github.com/Leonxlnx/earshot) | วิเคราะห์ไฟล์เสียง ตรวจจังหวะและความดังเทียบกับวิดีโอ สร้าง Sound Effects จากคำอธิบาย และออกแบบเสียงสำหรับ UI เกม และคลิป; ทำงานบน CPU ผ่าน CLI, MCP และ Claude Code plugin | เครื่องมือและ Skills อ้างอิง ยังไม่ติดตั้ง · ฟังก์ชันวิเคราะห์บางตัวต้องดาวน์โหลดโมเดลเพิ่ม; ใช้เสียงที่มีสิทธิ์และตรวจใบอนุญาตของ Asset · [คลิปต้นทาง](https://www.facebook.com/reel/1169649946030058/) · [Ref Link](https://www.facebook.com/share/v/1KWvdDaYWm/) |
| [huashu-motion](https://github.com/alchaincyf/huashu-motion) | สร้างคลิปเปิดตัวสินค้าและเว็บด้วยแอนิเมชันจากโค้ด | Skill อ้างอิง ยังไม่ติดตั้ง · ตรวจความถูกต้องของสินค้าและสิทธิ์ภาพ เสียง รวมถึงค่าเครื่องมือเสริม · [Ref Link](https://www.facebook.com/share/v/1KWvdDaYWm/) |
| [rossark-motion](https://github.com/rossark0/rossark-motion-skill) | ทำ SVG มาสคอต ไอคอน โลโก้ และตัวละครให้เคลื่อนไหวใน React Native หรือ SwiftUI | Skill อ้างอิง ยังไม่ติดตั้ง · ใช้ภาพที่มีสิทธิ์และวัดประสิทธิภาพบนอุปกรณ์จริง · [Ref Link](https://www.facebook.com/share/v/1KWvdDaYWm/) |
| [take-one](https://github.com/talsiach/take-one) | เวิร์กโฟลว์สร้างคลิปจากบรีฟ ตั้งแต่บท ภาพ เสียง การตัดต่อ และรอบรีวิว | Skill อ้างอิง ยังไม่ติดตั้ง · ให้เจ้าของตรวจบรีฟและผลลัพธ์ ตรวจสิทธิ์สื่อและค่าโมเดล · [Ref Link](https://www.facebook.com/share/v/1KWvdDaYWm/) |
| [reanimate](https://github.com/kunguma-vishnu/reanimate) | ศึกษาจังหวะและโครงสร้างแอนิเมชันจากสื่ออ้างอิงที่ได้รับอนุญาต และสร้างงาน HTML/GSAP พร้อมตรวจเฟรม | Skill อ้างอิง ยังไม่ติดตั้ง · ไม่คัดลอกงานหรือแอนิเมชันที่ไม่มีสิทธิ์; ใช้สื่อของตนเองหรือมีใบอนุญาต · [Ref Link](https://www.facebook.com/share/v/1KWvdDaYWm/) |
| [Argo](https://github.com/shreyaskarnik/argo) | สร้างวิดีโอเดโมเว็บแอปจาก Playwright พร้อมบันทึกจอ คำบรรยาย และเสียงพากย์ | Skill อ้างอิง ยังไม่ติดตั้ง · ใช้แอปที่ได้รับอนุญาตและข้อมูลจำลอง ไม่บันทึกข้อมูลลับ · [Ref Link](https://www.facebook.com/share/v/1KWvdDaYWm/) |
| [explainroo](https://github.com/vincentsch/explainroo) | สร้างวิดีโออธิบายและเดโมจากสคริปต์ มีเสียงบรรยาย จังหวะคำ และเรนเดอร์ MP4 | Skill อ้างอิง ยังไม่ติดตั้ง · ตรวจข้อเท็จจริง ภาษา สิทธิ์เสียงและสื่อ · [Ref Link](https://www.facebook.com/share/v/1KWvdDaYWm/) |
| [video-director](https://github.com/win4r/video-director) | แนวทางกำกับและตรวจคุณภาพวิดีโอแบบ code-rendered HTML/Canvas | Skill อ้างอิง ยังไม่ติดตั้ง · ใช้เกณฑ์คุณภาพ ตรวจตัวอย่างก่อนเรนเดอร์จริง · [Ref Link](https://www.facebook.com/share/v/1KWvdDaYWm/) |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | สร้างและแก้ไขวิดีโอ HTML/CSS แล้วเรนเดอร์ MP4 | framework/skills · ตรวจบริการภายนอก · [Ref Link](https://www.facebook.com/reel/2034450317249789/?fs=e&fs=e) |
| [Ghost Editor](https://github.com/kurbaitaev/ghost-editor) | Skill/เครื่องมือ AI ตัดคลิปพูด เลือกช่วงที่เหมาะสม ใส่ซับและกราฟิก พร้อมตรวจผล; ต้นทางเน้น macOS Apple Silicon ตรวจความเข้ากันได้และค่า API ก่อนใช้ | อ้างอิง · ยังไม่ติดตั้ง · [Ref Link](https://www.facebook.com/reel/2034450317249789/?fs=e&fs=e) · [Ref Link · LazyProductive](https://www.facebook.com/reel/2579711142548201/?fs=e&fs=e) |
| [FFmpeg Skill](https://github.com/kajisho5/ffmpeg-skill) | Skill สำหรับ Agent สั่ง FFmpeg ตัดต่อ ปรับขนาด ใส่คำบรรยายและตรวจไฟล์ผลลัพธ์ในเครื่อง; แยกจากตัวโปรแกรม FFmpeg ที่มีในคลังแล้ว | อ้างอิง · ยังไม่ติดตั้ง · [Ref Link](https://www.facebook.com/reel/2034450317249789/?fs=e&fs=e) · [Ref Link · LazyProductive](https://www.facebook.com/reel/2579711142548201/?fs=e&fs=e) |
| [Claude Shorts](https://github.com/AgriciDaniel/claude-shorts) | คัดช่วงเด่นจากวิดีโอยาว ทำคลิปแนวตั้ง ใส่ซับและตรวจจังหวะตัด; ใช้สื่อที่ได้รับอนุญาต ตรวจ OS และ dependencies ก่อนใช้ | อ้างอิง · ยังไม่ติดตั้ง · [Ref Link](https://www.facebook.com/reel/2034450317249789/?fs=e&fs=e) · [Ref Link · LazyProductive](https://www.facebook.com/reel/2579711142548201/?fs=e&fs=e) |
| [Higgsfield Skills](https://github.com/higgsfield-ai/skills) | ชุด Skills ทางการของ Higgsfield ใช้กับ Agent เพื่อสร้างภาพ วิดีโอ explainer และ motion จากบรีฟ | อ้างอิง · ยังไม่ติดตั้ง · ยังไม่ยืนยัน repo ที่ผู้สร้างคลิปแจก; ใช้บัญชีและเครดิตตามบริการ; [CLI](https://higgsfield.ai/cli) · [Ref Link](https://www.facebook.com/reel/2579711142548201/?fs=e&fs=e) |
| [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | ระบบ Open Source สำหรับวางแผน สคริปต์ storyboard แอนิเมชัน ตัดต่อและเรนเดอร์วิดีโอ; ใช้โครงสร้างสื่ออ้างอิงที่ได้รับอนุญาตเพื่อสร้างงานใหม่ | อ้างอิง · ยังไม่ติดตั้ง · AGPL-3.0 ตรวจ license, dependencies และค่าโมเดล; ไม่คัดลอกผลงานหรือเพลงที่ไม่มีสิทธิ์ · [Ref Link](https://www.facebook.com/reel/2579711142548201/?fs=e&fs=e) |
| [ReelMimic](https://github.com/edenfunf/reelmimic) | วิเคราะห์รูปแบบจังหวะและการเล่าเรื่องจากวิดีโอที่ได้รับอนุญาต เพื่อสร้างแอนิเมชัน 2D ใหม่ด้วย Claude Code หรือ Codex; ไม่คัดลอกงานหรือเพลงที่ไม่มีสิทธิ์ ไม่โพสต์อัตโนมัติ | อ้างอิง · ยังไม่ติดตั้ง · [Ref Link](https://www.facebook.com/reel/2034450317249789/?fs=e&fs=e) |
| [Motion Skills](https://github.com/iart-ai/motion-skills) | ชุด Skills สำหรับกราฟิกเคลื่อนไหว ตัวอักษร กราฟข้อมูล และวิดีโออธิบาย; แยกจาก Remotion/Manim Skills ที่มีอยู่ ตรวจสิทธิ์และ dependencies ก่อนติดตั้ง | อ้างอิง · ยังไม่ติดตั้ง · [Ref Link](https://www.facebook.com/reel/2034450317249789/?fs=e&fs=e) |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | เครื่องมือ CLI สำหรับดาวน์โหลดวิดีโอ เสียง หรือซับที่ผู้ใช้มีสิทธิ์และบริการอนุญาตเท่านั้น; ไม่ใช้ดึงเพลงที่มีลิขสิทธิ์หรือหลบเลี่ยงข้อจำกัดการเข้าถึง | อ้างอิง · ยังไม่ติดตั้ง · [Ref Link](https://www.facebook.com/reel/2034450317249789/?fs=e&fs=e) |
| [Whisper](https://github.com/openai/whisper) | โมเดลรู้จำเสียงและถอดเสียงหลายภาษา เหมาะจัดทำซับและค้นช่วงคำพูด; รักษาความลับของไฟล์เสียงและตรวจความถูกต้องของผลถอดเสียง | อ้างอิง · ยังไม่ติดตั้ง · [Ref Link](https://www.facebook.com/reel/2034450317249789/?fs=e&fs=e) |

| [Three.js Skills](https://github.com/CloudAI-X/threejs-skills) | ชุด Skills สำหรับสร้างฉาก กล้อง แสง วัสดุ shader และ asset 3D ด้วย Three.js; ตรวจเวอร์ชัน API ก่อนนำไปใช้ | อ้างอิง · ยังไม่ติดตั้ง · [Ref Link](https://www.facebook.com/reel/2034450317249789/?fs=e&fs=e) |
| [Awesome Claude Video Skills](https://github.com/zhuyansen/awesome-claude-video-skills) | สารบัญ repos และ Skills ด้านตัดต่อ วิดีโออธิบาย แอนิเมชัน และงานสร้างสื่อ; ระดับความปลอดภัยที่ผู้รวบรวมระบุไม่ใช่หลักประกัน ตรวจ license, source และ permissions เองก่อนติดตั้ง | อ้างอิง · ยังไม่ติดตั้ง · [Ref Link](https://www.facebook.com/reel/2034450317249789/?fs=e&fs=e) |
| [Motion Design](https://github.com/LottieFiles/motion-design-skill) | หลัก timing, easing, choreography และ micro-interactions ใช้กับหลายไลบรารีแอนิเมชัน | Skill อ้างอิง · ตรวจความอ่านง่ายและ reduced motion · [คลิปต้นทาง](https://www.facebook.com/reel/1738318034670503/) |
| [Remotion Skills](https://github.com/remotion-dev/skills) | แนวทางสร้างวิดีโอจาก React แบบควบคุมเฟรม จังหวะ ข้อความและสื่อ | ชุด Skills อ้างอิง · ตรวจสิทธิ์สื่อและเงื่อนไข Remotion ก่อนใช้ · [คลิปต้นทาง](https://www.facebook.com/reel/1738318034670503/) · [Ref Link](https://www.facebook.com/reel/29501601579471516/?fs=e&fs=e) |
| [GSAP Skills](https://github.com/greensock/gsap-skills) | หลักการแอนิเมชัน JavaScript ด้วย timeline, easing, ScrollTrigger และปลั๊กอิน | ชุด Skills ทางการอ้างอิง · ตรวจความเข้ากันได้และประสิทธิภาพ · [คลิปต้นทาง](https://www.facebook.com/reel/1738318034670503/) · [Ref Link](https://www.facebook.com/reel/29501601579471516/?fs=e&fs=e) |
| [Manim Skill](https://github.com/Yusuke710/manim-skill) | สร้างวิดีโออธิบายคณิตศาสตร์ กราฟ สมการ และอัลกอริทึมด้วย Manim พร้อมซับ/เสียงพูดที่เลือกได้ | Skill อ้างอิง · ต้องเตรียม Python และ dependencies; ใช้เสียงที่มีสิทธิ์ · [คลิปต้นทาง](https://www.facebook.com/reel/1738318034670503/) · [Ref Link](https://www.facebook.com/reel/29501601579471516/?fs=e&fs=e) |
| [FFmpeg](https://ffmpeg.org/) | เครื่องมือ CLI ประมวลผลเสียงและวิดีโอ เช่น ตัดช่วง รวมคลิป แปลงฟอร์แมต ใส่ซับ และเข้ารหัส MP4; ตรวจการติดตั้ง ฟอนต์ และสิทธิ์สื่อก่อนใช้ | เครื่องมืออ้างอิง · ยังไม่ติดตั้ง · [คู่มือ](https://ffmpeg.org/documentation.html) · [Ref Link](https://www.facebook.com/reel/29501601579471516/?fs=e&fs=e) |
| [MoviePy](https://github.com/Zulko/moviepy) | ไลบรารี Python สำหรับตัดและประกอบคลิป ภาพ ข้อความ และเสียง พร้อมส่งออกวิดีโอ; ต้องตรวจ Python, FFmpeg และ dependencies ตามเวอร์ชัน | เครื่องมืออ้างอิง · ยังไม่ติดตั้ง · [คู่มือ](https://zulko.github.io/moviepy/) · [Ref Link](https://www.facebook.com/reel/29501601579471516/?fs=e&fs=e) |
| [MCP for Blender](https://github.com/ahujasid/mcp-for-blender) | MCP เชื่อม Claude Code หรือ Codex กับ Blender เพื่อช่วยสร้างโมเดล จัดฉาก แสง วัสดุ และตรวจภาพเรนเดอร์ | อ้างอิง ยังไม่ติดตั้ง · เป็นเครื่องมือของชุมชน ไม่ใช่ของ Blender Foundation; ตรวจสิทธิ์การแก้ไฟล์และการเชื่อมต่อก่อนใช้ · [คลิปต้นทาง](https://www.facebook.com/reel/1508463991431370/) · [คู่มือจากคลิป](https://store.heyjune.dev/posts/free-animation-tools) · [Ref Link](https://www.facebook.com/share/r/1AEeVdQVEF/) |
| [Nuea AI Blender House Skill](https://github.com/HaNorthRich/nuea-ai-blender-house-skill) | Skill สำหรับ Claude สร้างโมเดลบ้านใน Blender ผ่าน MCP ตามลำดับงาน พร้อมบันทึกปริมาณเพื่อเตรียม BOQ; ผู้สร้างระบุว่ารุ่น 2.0 รองรับบ้านสองชั้น ส่วน DraftCAD เป็น Skill เฉพาะผู้เรียนคอร์ส ไม่ได้แจกสาธารณะ; แบบและการคำนวณต้องผ่านสถาปนิกและวิศวกรก่อนก่อสร้างหรือยื่นขออนุญาต | อ้างอิง · ยังไม่ติดตั้ง · [ต้นทาง/คู่มือ](https://skill.nueaai.com) · [Ref Link](https://youtube.com/shorts/OUVirY_mJGM?si=Pln-ztDO42F-xmXt) |
| [CADCraft](https://github.com/storytold/cadcraft) | เครื่องมือ CAD โอเพนซอร์สในกลุ่ม Crafting Apps สำหรับสร้างและแก้แบบ 2D พร้อมมิติและเลเยอร์ ผ่าน MCP/CLI; ตรวจความถูกต้องของแบบและความเข้ากันได้ของ DXF/DWG ก่อนใช้งานจริง | อ้างอิง · ยังไม่ติดตั้ง · [ต้นทาง/คู่มือ](https://github.com/storytold/cadcraft/blob/main/README.md) · [Ref Link](https://youtube.com/shorts/OUVirY_mJGM?si=Pln-ztDO42F-xmXt) |
| [Explainer Video](https://github.com/doorlessai/explainer-video) | สร้างวิดีโออธิบาย 2D/3D ด้วย Three.js/WebGL/Canvas จากโค้ดแก้ไขได้ มีเทมเพลต 132 แบบ ณ เวลาตรวจสอบ และเรนเดอร์ MP4 บนเครื่อง | skill อ้างอิง · ต้องมี Node.js, Python, FFmpeg, Chrome; ตรวจสิทธิ์สื่อและค่าใช้จ่ายบริการเสริม · [คลิปต้นทาง](https://youtube.com/shorts/LQOncCF5cxI) |
| [Lemo-Opuscar](https://github.com/lemomo-ai/lemo-opuscar) | คลังสไตล์สร้างวิดีโอด้วยโค้ดสำหรับ Claude Code มี 99 รูปแบบใน 15 หมวด ณ เวลาตรวจสอบ พร้อมตัวอย่างและคู่มือแต่ละสไตล์ | อ้างอิง ยังไม่ติดตั้ง · ตรวจเงื่อนไข CC BY-NC 4.0 สำหรับคู่มือและสไตล์ รวมถึงสิทธิ์ของภาพ เสียง และสื่อที่ใช้; ไม่คัดลอกทั้งชุด · [Gallery ภาษาอังกฤษ](https://lemomo-ai.github.io/lemo-opuscar/) · [คลิปต้นทาง](https://www.facebook.com/reel/964418526495437/) · [Ref Link](https://www.facebook.com/share/v/1HEYYyxmaH/) |
| [Claude Video Editing Prompt Recipes](https://www.facebook.com/reel/29560348243648480/) | ชุดตัวอย่างคำสั่ง 5 แบบ: /despace ตัดช่วงเงียบ, /captions ใส่ซับ, /animations ใส่แอนิเมชัน, /zooms ซูม, /colorgrade ปรับสี | prompt อ้างอิงจาก Qi AI & Tech · ไม่ยืนยันว่าเป็น Skill หรือคำสั่งที่ติดตั้งได้จริง; ชุดเพิ่มเติมจากผู้สร้างยังไม่ได้รับ |
| [Shaders](https://github.com/shader-effects-inc/shaders) | เอฟเฟกต์ภาพ WebGPU สำหรับเว็บและ UI | library/skill · ตรวจ compatibility และ performance |

รายการเดิมที่พบซ้ำ: [Matt Pocock Skills, Ponytail, Caveman](#development) ไม่เพิ่มซ้ำ · Agent Skills ของ Addy Osmani เป็นแหล่งที่ตรงกับคำอธิบาย แต่ยังไม่เห็นชื่อเจ้าของในคลิป จึงติดป้ายรอยืนยัน

ที่มา: [Boom Big Nose — 7 repos](https://www.facebook.com/reel/1810149986984634/) · [Agency Agents](https://www.facebook.com/reel/1630937184985779/) · [Dotpan — 10 ตัวช่วย](https://www.facebook.com/reel/1645151630351865/)

### งานเขียนและการตลาด

| ชื่อ | นิยาม | ประเภทและข้อควรระวัง |
|---|---|---|
| [Humanizer](https://github.com/blader/humanizer) | เกลาภาษาให้กระชับเป็นธรรมชาติ | skill · รักษาข้อเท็จจริงและความหมาย |
| [Claude Prompt Recipes](https://www.facebook.com/reel/1101554666044352/) | ตัวอย่างชื่อ Prompt 4 แบบจากคลิป: /godmode ขอคำวิจารณ์ตรงประเด็น, /artifact ขอสร้างงานโต้ตอบ, /ghost เกลาภาษาเป็นธรรมชาติ, /L99 ขอวิเคราะห์เชิงลึก | Prompt อ้างอิง ไม่ใช่คำสั่งลับหรือโหมดพิเศษทางการ; ไม่ปลดข้อจำกัด ไม่รับประกันความถูกต้องหรือการผ่านเครื่องมือตรวจ AI · ข้อ 5 ไม่เปิดเผย ไม่แต่งเติม · [คู่มือ Artifacts](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them) |
| [Marketing Skills](https://github.com/coreyhaines31/marketingskills) | SEO, CRO, copywriting และวัดผลการตลาด | ชุด skills |
| [Social Media Skills (17)](https://github.com/charlie947/social-media-skills) | ชุด 17 Skills ของ Charlie Hills สำหรับ Voice Builder, ร่างโพสต์ LinkedIn, ค้นคว้าหัวข้อ, วิเคราะห์ผล, สคริปต์ Reel และ Prompt ภาพ | ชุด Skills อ้างอิง · ใช้เฉพาะตัวอย่างงานเขียนและข้อมูลที่เจ้าของอนุญาต ตรวจข้อเท็จจริงก่อนเผยแพร่ · [คลิปต้นทาง](https://www.facebook.com/reel/1135126372317931/) |
| [TryPost](https://github.com/trypostit/trypost) | ระบบวางแผนโพสต์และตั้งเวลาเผยแพร่ข้ามแพลตฟอร์ม มี MCP และ REST API | อ้างอิง ยังไม่ติดตั้ง · ใช้ร่างและ preview ก่อน; เจ้าของต้องอนุมัติการตั้งเวลาและเผยแพร่ ตรวจข้อกำหนด API และ AGPL-3.0 · [Ref Link](https://www.facebook.com/share/r/1GhL4cg75c/) |
| [AI Video & Facebook Workflow](https://www.facebook.com/share/v/1Ds4zbQC1w/) | แนวทางวิเคราะห์หัวข้อ วางแผน สร้างและตรวจคลิป เตรียมร่างโพสต์ Facebook | อ้างอิง ยังไม่ติดตั้ง · Workflow อ้างอิง ไม่ใช่ Skill ที่ยืนยันว่าติดตั้งได้; ตรวจข้อเท็จจริง สิทธิ์สื่อ และให้เจ้าของอนุมัติก่อนเผยแพร่ · [Ref Link](https://www.facebook.com/share/v/1Ds4zbQC1w/) |
| [YouTube Channel Starter Prompts](https://school.ii23.dev/articles/claude-channel-starter-prompts) | แนวทาง 5 ขั้น: เลือกหัวข้อช่อง วาง 30 ไอเดียคลิป ร่างสคริปต์ ออกแบบปก และทบทวนยอดวิว/Retention จากข้อมูลจริงหลังเผยแพร่ | Prompt Workflow อ้างอิง ไม่ใช่ Skill ติดตั้ง · ตรวจความต้องการตลาดและข้อเท็จจริง ใช้ตัวเลขจริง ไม่สรุปจากตัวอย่างน้อย |

### ออกแบบ UI และเอกสาร

| ชื่อ | นิยาม | ประเภทและข้อควรระวัง |
|---|---|---|
| [Taste Skill](https://github.com/Leonxlnx/taste-skill) | จัด art direction และตรวจเว็บให้มีเอกลักษณ์ | skill · ใช้คู่กับ CI และ Impeccable · [Ref Link](https://www.facebook.com/reel/1046432594444548/?fs=e&fs=e) |
| [Vercel Web Design Guidelines](https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines) | Skill ทางการสำหรับตรวจ UI code ตาม Web Interface Guidelines เช่น accessibility, focus, ฟอร์ม, responsive, typography, motion และ performance; รายงานจุดที่ต้องแก้พร้อมอ้างอิงไฟล์และบรรทัด | อ้างอิง · ยังไม่ติดตั้ง · ใช้ควบคู่การทดสอบหน้าจอและผู้ใช้จริง · [เอกสาร](https://vercel.com/docs/agent-resources/skills) · [Ref Link](https://www.facebook.com/reel/1046432594444548/?fs=e&fs=e) |
| [frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) | สร้าง UI ที่มีเอกลักษณ์ด้วยระบบสี ฟอนต์ เลย์เอาต์และการทบทวนตาม brief | Skill ทางการของ Anthropic อ้างอิง · ใช้คู่ CI และ Impeccable · [คลิปต้นทาง](https://www.facebook.com/reel/1738318034670503/) |
| [Unslop](https://github.com/heydamir/unslop) | Skill ของ Damir Sokolovsky (@heydamir) ตรวจปัญหา UI เสนอทิศทางก่อนแก้ระยะห่าง สี ตัวอักษรและเลย์เอาต์; CC BY 4.0 ให้เครดิตผู้สร้างและลิงก์ต้นทาง | อ้างอิง · ยังไม่ติดตั้ง · ตรวจเว็บเดิมคู่กับ Impeccable; ไม่แต่งรีวิวหรือคะแนนที่ไม่มีข้อมูลจริง · [Ref Link](https://www.facebook.com/reel/1652148286233393/?fs=e&fs=e) |
| [Hallmark](https://github.com/Nutlope/hallmark) | Skill ของ Nutlope/Together AI สำหรับ Claude Code, Codex และ Cursor สร้างหรือปรับ UI ด้วยธีมและเกณฑ์ตรวจในเบราว์เซอร์; MIT | อ้างอิง · ยังไม่ติดตั้ง · คะแนนผ่านเกณฑ์ไม่ใช่การรับรองความสวยหรือ usability; ห้ามสร้างข้อมูลร้านหรือรีวิวเท็จ · [Ref Link](https://www.facebook.com/reel/1652148286233393/?fs=e&fs=e) |
| [Atropos](https://atroposjs.com/) | ไลบรารี JavaScript สำหรับเอฟเฟกต์ 3D parallax บนเมาส์และสัมผัส รองรับ React และ Web Components | อ้างอิง · ยังไม่ติดตั้ง · ใช้เฉพาะจุดที่เหมาะสม ตรวจ reduced motion และมือถือ · [Ref Link](https://www.facebook.com/reel/1652148286233393/?fs=e&fs=e) |
| [React Bits](https://github.com/DavidHDev/react-bits) | คลังตัวอย่าง React components และ backgrounds พร้อมโค้ดปรับแต่งได้ เลือก CSS/Tailwind และ JS/TS | อ้างอิง · ยังไม่ติดตั้ง · มี free และ Pro; ตรวจเงื่อนไขการใช้และแจกจ่าย components; [คู่มือ](https://reactbits.dev/get-started/introduction) · [Ref Link](https://www.facebook.com/reel/1652148286233393/?fs=e&fs=e) |
| [MotionSites](https://motionsites.ai/) | คลังตัวอย่างเว็บไซต์และ prompt สำหรับ motion-rich UI เลือกดูตัวอย่างและเทมเพลตฟรีหรือเสียเงิน | อ้างอิง · ยังไม่ติดตั้ง · ตรวจ license และปรับให้เข้ากับ CI; ไม่คัดลอกข้อมูลแบรนด์หรือเนื้อหาที่ไม่ได้รับสิทธิ์ · [Ref Link](https://www.facebook.com/reel/1652148286233393/?fs=e&fs=e) |
| [Astryx](https://github.com/meta/astryx) | Design System ของ Meta สำหรับ React และ StyleX พร้อม UI components, themes, accessibility และเครื่องมือสำหรับ Agent | อ้างอิง ยังไม่ติดตั้ง · ทดสอบความเข้ากันได้ของเฟรมเวิร์กและ CI ก่อนนำเข้า · [Ref Link](https://www.facebook.com/share/r/1GhL4cg75c/) · [Ref Link](https://www.facebook.com/reel/1046432594444548/?fs=e&fs=e) |
| [Wondelai UX Design Skills (9)](https://github.com/wondelai/skills) | ชุดอ้างอิงการรีวิวเว็บและแอปจากแนวคิดดีไซน์ 9 แหล่งในคลิป; เลือกใช้คู่ Impeccable ตามงาน | ชุด Skills อ้างอิง ยังไม่ติดตั้ง · ตรวจสิทธิ์และใช้แนวคิด ไม่ทำสำเนาหนังสือ · [คลิปต้นทาง](https://www.facebook.com/reel/4263856577248708/) |
| [Wondelai: refactoring-ui](https://github.com/wondelai/skills/tree/main/refactoring-ui) | จัดลำดับสายตา ระยะห่าง สี และคอนทราสต์ (แนวคิดจาก Refactoring UI) | UX Skill อ้างอิง · ทดสอบกับผู้ใช้จริงและตรวจ accessibility · [Ref Link](https://www.facebook.com/reel/4263856577248708/) |
| [Wondelai: ux-heuristics](https://github.com/wondelai/skills/tree/main/ux-heuristics) | ตรวจการนำทางและลดภาระการตัดสินใจของผู้ใช้ (แนวคิดจาก Don't Make Me Think) | UX Skill อ้างอิง · ทดสอบกับผู้ใช้จริงและตรวจ accessibility · [Ref Link](https://www.facebook.com/reel/4263856577248708/) |
| [Wondelai: design-everyday-things](https://github.com/wondelai/skills/tree/main/design-everyday-things) | ตรวจความชัดเจนของการควบคุมและ feedback หลังใช้งาน (แนวคิดจาก The Design of Everyday Things) | UX Skill อ้างอิง · ทดสอบกับผู้ใช้จริงและตรวจ accessibility · [Ref Link](https://www.facebook.com/reel/4263856577248708/) |
| [Wondelai: hooked-ux](https://github.com/wondelai/skills/tree/main/hooked-ux) | ทบทวนเหตุผลที่ผู้ใช้กลับมาใช้ โดยไม่ใช้รูปแบบบังคับหรือหลอกลวง (แนวคิดจาก Hooked) | UX Skill อ้างอิง · ทดสอบกับผู้ใช้จริงและตรวจ accessibility · [Ref Link](https://www.facebook.com/reel/4263856577248708/) |
| [Wondelai: microinteractions](https://github.com/wondelai/skills/tree/main/microinteractions) | ออกแบบสถานะและการตอบสนองของปุ่ม ฟอร์ม และการโหลด (แนวคิดจาก Microinteractions) | UX Skill อ้างอิง · ทดสอบกับผู้ใช้จริงและตรวจ accessibility · [Ref Link](https://www.facebook.com/reel/4263856577248708/) |
| [Wondelai: lean-ux](https://github.com/wondelai/skills/tree/main/lean-ux) | ตั้งสมมติฐาน ทดลองต้นแบบ และทบทวนข้อมูลผู้ใช้ (แนวคิดจาก Lean UX) | UX Skill อ้างอิง · ทดสอบกับผู้ใช้จริงและตรวจ accessibility · [Ref Link](https://www.facebook.com/reel/4263856577248708/) |
| [Wondelai: web-typography](https://github.com/wondelai/skills/tree/main/web-typography) | ตรวจการอ่าน ฟอนต์ ขนาดตัวอักษร และลำดับหัวข้อ (แนวคิดจาก On Web Typography) | UX Skill อ้างอิง · ทดสอบกับผู้ใช้จริงและตรวจ accessibility · [Ref Link](https://www.facebook.com/reel/4263856577248708/) |
| [Wondelai: ios-hig-design](https://github.com/wondelai/skills/tree/main/ios-hig-design) | ทบทวนความสอดคล้องของ UI กับแนวทางแพลตฟอร์ม Apple (แนวคิดจาก Apple Human Interface Guidelines) | UX Skill อ้างอิง · ทดสอบกับผู้ใช้จริงและตรวจ accessibility · [Ref Link](https://www.facebook.com/reel/4263856577248708/) |
| [Wondelai: steve-jobs-design-review](https://github.com/wondelai/skills/tree/main/steve-jobs-design-review) | ทบทวนความเรียบง่าย ความสอดคล้อง และคุณค่าของผลิตภัณฑ์ (แนวคิดจาก Steve Jobs Design Review) | UX Skill อ้างอิง · ทดสอบกับผู้ใช้จริงและตรวจ accessibility · [Ref Link](https://www.facebook.com/reel/4263856577248708/) |
| [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | เลือกสี ฟอนต์ layouts และ design system | skill · [Ref Link](https://www.facebook.com/reel/1046432594444548/?fs=e&fs=e) · ตรงกับคำอธิบายในคลิป แต่ยังไม่เห็นชื่อช่วงต้นชัด |
| [Archify](https://github.com/tt-a1i/archify) | สร้างไดอะแกรมแบบโต้ตอบจากคำอธิบาย | skill · ตรวจความถูกต้องของแผนภาพ |
| [PPT Master](https://github.com/hugohe3/ppt-master) | สร้าง PPTX ที่แก้ไขวัตถุได้จากเอกสาร | skill/workflow · ตรวจ dependencies และแม่แบบ CI |
| [Anthropic Skills](https://github.com/anthropics/skills) | ตัวอย่าง skills สำหรับ Word, PDF, PowerPoint และ Excel | ชุด skills · แยกจาก Cowork plugins; ตรวจ license รายสกิล |

### Local AI Models — ไม่ใช่ Skill

| ชื่อ | นิยาม | ประเภทและข้อควรระวัง |
|---|---|---|
| [Inkling 2 Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | โมเดล open weights รับข้อความและภาพ ตอบข้อความ รัน local ได้ | โมเดล · ตรวจ RAM/VRAM และเงื่อนไขก่อนใช้; ยังไม่ได้ติดตั้ง · [Ref Link](https://www.facebook.com/reel/1334881782098724/) |
| [Inference Optimisation](https://github.com/sybil-solutions/inference-optimisation-skill) | Skill สำหรับวัดและปรับความเร็ว Local LLM เช่น decode, prefill, KV cache และเวลาเริ่มตอบ ภายใต้ข้อจำกัดหน่วยความจำ | อ้างอิง ยังไม่ติดตั้ง · ค่า benchmark ขึ้นกับ hardware และ model; ทดสอบความถูกต้องและเสถียรภาพก่อนใช้งาน · [Ref Link](https://www.facebook.com/share/r/1GhL4cg75c/) |

รายการซ้ำจากคลิปล่าสุด: [Impeccable](#core-skills), Diagram Design และ HyperFrames (ดูด้านบน) ไม่เพิ่มรายการซ้ำ · รายการใหม่จากคลิป Dotpan ใช้ repo ต้นทางที่ตรงชื่อและหน้าที่; ชื่อเจ้าของในคลิปยังไม่ได้ยืนยันทุกตัว

ที่มาเพิ่มเติม: [Inkling 2 Mini — Boom Big Nose](https://www.facebook.com/reel/1334881782098724/) · [Dotpan — 10 ปลั๊กอิน](https://www.facebook.com/reel/1458639248927061/) · [ประกาศโมเดลจาก Thinking Machines Lab](https://thinkingmachines.ai/news/inkling-2-mini/)

<a id="knowledge-management"></a>
## Knowledge Management — จัดการคลังความรู้ด้วย Obsidian และ LLM Wiki

แหล่งแนะนำ: [Yo Lets AI — Obsidian vs LLM Wiki](https://www.youtube.com/shorts/2yfkp_NMkEM) · ตรวจต้นทาง 26 ธ.ค. 2569 · **อ้างอิง ยังไม่ได้ติดตั้งหรือเชื่อม Vault**

| รายการ | นิยามและการใช้งาน | ประเภท |
|---|---|---|
| [Obsidian](https://obsidian.md/) | แอปจัดโน้ต Markdown ใน Vault บนเครื่อง เชื่อมโน้ตและดูกราฟความสัมพันธ์ | แอป |
| [LLM Wiki — Andrej Karpathy](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) | แนวทางให้ AI สร้างและบำรุงวิกิ Markdown จากแหล่งข้อมูลดิบอย่างต่อเนื่อง พร้อมสารบัญ แหล่งอ้างอิง และการตรวจความขัดแย้ง | แนวทาง ไม่ใช่แอปหรือสกิลติดตั้ง |
| [Obsidian Skills](https://github.com/obsidianmd/obsidian-skills) | ชุดสกิลทางการสำหรับ Agent หลายตัว รวม Claude Code และ Codex; ลิงก์เก่า kepano/obsidian-skills เปลี่ยนไปยังต้นทางนี้ | ชุด 7 สกิลอ้างอิง |
| [Claude Projects & Project Instructions](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects) | แยกงานตามโปรเจกต์ กำหนดบทบาท/รูปแบบงานใน Project Instructions และเพิ่มเอกสารที่ได้รับอนุญาตไว้ใน Project Knowledge ให้ใช้ร่วมในแชทของโปรเจกต์ | ฟีเจอร์ Claude / แนวทาง ไม่ใช่ Skill · ตรวจการแชร์และ account memory ก่อนใส่ข้อมูลส่วนตัวหรือข้อมูลงาน · [คลิป Make the Cool](https://www.youtube.com/shorts/4aZD2cK1U6M) |

### Obsidian Skills — นิยาม 7 สกิล

| Skill | ใช้ทำอะไร |
|---|---|
| obsidian-markdown | เขียนและแก้โน้ต Markdown, wikilinks, properties และ callouts |
| obsidian-bases | จัดมุมมองและตัวกรองข้อมูลโน้ตในไฟล์ .base |
| json-canvas | สร้างและแก้แผนภาพ .canvas เชื่อมโหนดและกลุ่ม |
| obsidian-cli | ค้นหา อ่านและจัดการ Vault ผ่าน CLI ที่ได้รับสิทธิ์ |
| obsidian-headless | ใช้ Sync และ Publish ผ่าน CLI โดยไม่ต้องเปิดแอป Desktop |
| defuddle | แปลงเนื้อหาหน้าเว็บสาธารณะเป็น Markdown ที่อ่านง่าย |
| knap | สร้างเอกสาร Markdown จากเทมเพลตและ JSON/CSV |

**แนวทางสำหรับ WRS Skill Hub:** เก็บคลังสกิลและ Git เป็นแหล่งอ้างอิงเดิม; หากจะสร้าง Wiki ให้แยก Vault ทดลองส่วนตัวก่อน ใช้ raw/ เก็บต้นฉบับที่ได้รับอนุญาตแบบอ่านอย่างเดียว, wiki/ เก็บสรุปที่ AI สร้างพร้อมลิงก์หลักฐาน, index.md ค้นหา, log.md บันทึกการปรับปรุง. กำหนดกติกา ingest/query/lint ใน AGENTS.md หรือ CLAUDE.md ให้ตรวจข้อมูลเก่า ความขัดแย้ง ลิงก์เสีย และสิทธิ์ก่อนเขียน. ใช้ Obsidian เปิดอ่าน/ทบทวนวิกิ; ไม่ถือว่าวิกิ AI แทนเอกสารควบคุม ISO หรือ SOP ที่อนุมัติแล้ว.

**เตรียมสำหรับใช้งานภายหลัง:** ตรวจ [คู่มือ CLI](https://obsidian.md/help/cli) และ [สารบัญการติดตั้ง/อัปเดตของต้นทาง](https://github.com/obsidianmd/obsidian-skills#installation) ก่อนเลือกสกิลให้แต่ละ Agent. Obsidian CLI ต้องใช้แอปและตั้งค่า CLI ตามคู่มือ; ห้ามเปิด Sync/Publish, เชื่อมบัญชี, ส่งข้อมูลบริษัทหรือเขียนทับเอกสารต้นฉบับโดยอัตโนมัติ. ยังไม่ได้ติดตั้งหรือเปลี่ยนโปรเจกต์อื่น.

<a id="core-skills"></a>
## Core Skills — มาตรฐานร่วมทุกโปรเจกต์

กำหนดทั้งสองเป็นสกิลหลักที่โปรเจกต์ปัจจุบันและโปรเจกต์ใหม่ควรมีให้เรียกใช้ โดยคงกติกาเฉพาะของแต่ละโปรเจกต์ไว้ สถานะปัจจุบัน: **อ้างอิง/กำหนดเป็น Core แล้ว · ยังไม่ยืนยันการติดตั้งหรือเปิดใช้ในโปรเจกต์จริง**

| สกิล | นิยามและเวลาที่ใช้ | แหล่ง |
|---|---|---|
| Task Observer | เรียนรู้จากคำแก้ไข ข้อผิดพลาด และรูปแบบงานซ้ำ บันทึกข้อสังเกต เสนอปรับสกิลหรือสร้างสกิลใหม่ให้เจ้าของตรวจอนุมัติ ใช้กับงานหลายขั้นตอนทุกโปรเจกต์ | [ต้นทาง Eoghan Henn / rebelytics (CC BY 4.0)](https://github.com/rebelytics/one-skill-to-rule-them-all) · [Codex adaptation (รุ่นฐานเก่ากว่า)](https://github.com/AllstarGER/one-skill-to-rule-them-all) |
| Impeccable | กำหนดทิศทางตรวจและเกลา UI/UX เช่น typography, spacing, accessibility, responsive, critique, audit และ polish ใช้ทุกโปรเจกต์ที่มีหน้าจอหรือชิ้นงาน UI; ไม่บังคับรันในงาน backend/CLI ที่ไม่มี UI | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) · [คู่มือต้นทาง](https://impeccable.style/) |

### แนวทางนำไปใช้ร่วมกัน

1. ติดตั้งระดับผู้ใช้แยกตาม Agent ที่ใช้จริง เพื่อไม่ต้องคัดลอกทุก repo; ตรวจเวอร์ชัน ไฟล์ประกอบ scripts และ hooks ก่อนติดตั้ง และทดลองในโปรเจกต์ตัวอย่างก่อนเปิดใช้จริง
2. Task Observer: อ่าน [User Guide](https://github.com/rebelytics/one-skill-to-rule-them-all/blob/main/USER-GUIDE.md) และติดตั้ง bundle ฉบับเต็ม ไม่คัดเฉพาะ SKILL.md; เพิ่มกติกา activation ใน CLAUDE.md/AGENTS.md ตามคู่มือของ Agent ที่เลือก ตรวจด้วยเซสชันใหม่ที่ไม่ได้เอ่ยชื่อสกิลโดยตรง การติดตั้งอย่างเดียวไม่ยืนยันว่า observer ทำงาน
3. Impeccable: ต้นทางมี `npx impeccable install` ให้เลือก global scope และ Agent; อัปเดตผ่าน `npx impeccable update` หลังตรวจเวอร์ชัน เปิด design hook เฉพาะที่ตรวจสอบและอนุมัติแล้ว รักษา CI/design system ของโปรเจกต์ ใช้ critique/audit ก่อนแก้และตรวจหน้าจอจริงหลังแก้
4. แยก observation log ของงานบริษัทกับงานส่วนตัว เก็บเฉพาะบทเรียนที่ไม่เปิดเผยความลับ credentials ข้อมูลลูกค้า หรือซอร์สที่ไม่อนุญาต; ไม่ส่ง log หรืออัปโหลดข้อสังเกตอัตโนมัติ ไม่ให้ observer แก้สกิลหรือ push เองจนเจ้าของทบทวน
5. ให้กติกานี้เป็น baseline สำหรับทุกโปรเจกต์; ไม่เปลี่ยนโปรเจกต์หรือค่าตั้งเดิมจากการเพิ่มรายการในคลังนี้

<a id="skill-sync"></a>
## Skill Management & Sync — จัดการสกิลข้าม Agent

- [Skill Hub — thesash](https://github.com/thesash/skill-hub) — **อ้างอิง ยังไม่ติดตั้ง · archived 2 ต.ค. 2569** เครื่องมือ CLI รวม SKILL.md ที่เดียวและเชื่อมด้วย symlink ให้ Claude Code, Codex และ Clawdbot เลือกสกิลเป็นราย Agent ได้
- ต้นทางระบุ `skill-hub init`, `skill-hub new <name>`, `skill-hub set <agent> <skills>` และ `skill-hub sync [agent]` สำหรับจัดการภายในเครื่องเดียว ไม่ใช่ระบบ GitHub auto-sync ข้ามเครื่อง; ใช้ Git แยกต่างหาก
- รองรับการติดตั้งตาม README บน macOS และ shell; Windows native ยังไม่ยืนยัน อย่าใช้ `set ... all` กับคลังจริงก่อนสำรองข้อมูลและทดลองในโฟลเดอร์จำลอง เพราะ sync อาจแทนที่โฟลเดอร์สกิลเดิม และต้นทางระบุว่า uninstall ยังไม่ได้ทดสอบ
- แนะนำเก็บเป็นแนวทางออกแบบก่อน ไม่เพิ่ม symlink หรือเปลี่ยนการตั้งค่า Agent จากคลังนี้

| ชื่อ | นิยาม | ประเภทและข้อควรระวัง |
|---|---|---|
| [skills-janitor](https://github.com/khendzel/skills-janitor) | สำรวจ Skill, subagent และ MCP ที่ติดตั้ง หาองค์ประกอบซ้ำหรือไม่ใช้ และต้นทุนบริบท | อ้างอิง ยังไม่ติดตั้ง · เริ่มแบบอ่านอย่างเดียว ตรวจคำสั่ง /skill-doctor และ /doctor ที่มีใน Claude Code รุ่นใหม่; สำรองก่อนลบ · [คลิป Dotpan](https://www.facebook.com/reel/1747149056350697) |
| [Claude Code Templates (AITMPL)](https://www.aitmpl.com/) | สารบัญ Open Source สำหรับค้นหา Skills, Subagents, Commands, Hooks, MCP และ Settings ของ Claude Code; ตรวจดูไฟล์ก่อนเลือกติดตั้ง | แหล่งค้นหาและ CLI อ้างอิง ยังไม่ติดตั้ง · ตรวจซอร์ส สิทธิ์ และผลกระทบต่อการตั้งค่าก่อนใช้ · [GitHub](https://github.com/davila7/claude-code-templates) · [คลิปต้นทาง](https://www.facebook.com/reel/1510185614282417/) |
| [skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) | สร้าง ปรับปรุง ทดสอบ และประเมิน Skill รวมถึงความแม่นยำในการเรียกใช้ | Skill ทางการของ Anthropic อ้างอิง · ทบทวนผลทดสอบก่อนนำไปใช้จริง · [คลิปต้นทาง](https://www.facebook.com/reel/1738318034670503/) |
| [claude-video (Watch)](https://github.com/bradautomates/claude-video) | เครื่องมืออ่านวิดีโอจากภาพและ Transcript พร้อมเวลา ให้ Agent สรุปความรู้ที่ได้รับอนุญาตเป็น SKILL.md ใช้ซ้ำได้; รองรับ Claude Code และ Codex ตามต้นทางล่าสุด | Skill/Plugin อ้างอิง ยังไม่ติดตั้ง · ใช้โหมด local สำหรับสื่อที่มีสิทธิ์และตรวจการส่งข้อมูลภายนอก; สรุปเฉพาะสิ่งที่มีหลักฐาน ตรวจความถูกต้องและสิทธิ์ก่อนเผยแพร่ Skill · [คู่มือภาษาไทย](https://joojhome-ai.vercel.app/reels/youtube-skill/) · [คลิปต้นทาง](https://www.facebook.com/reel/1124403240422186/) |

<a id="knowledge-work-plugins"></a>
## Enterprise & Knowledge Work — งานองค์กรและ Claude Cowork

[Anthropic Knowledge Work Plugins](https://github.com/anthropics/knowledge-work-plugins) — **อ้างอิง ยังไม่ติดตั้ง** ชุดปลั๊กอินของ Anthropic สำหรับ Cowork และ Claude Code โดยรวมสกิล คำสั่ง และ MCP ตามหน้าที่; ไม่ถือว่าปลั๊กอินทั้งชุดใช้ได้กับ Codex โดยตรง

| Plugin | งานที่เหมาะ |
|---|---|
| [Productivity](https://github.com/anthropics/knowledge-work-plugins/tree/main/productivity) | งานค้าง ปฏิทิน และแผนงานประจำวัน |
| [Sales](https://github.com/anthropics/knowledge-work-plugins/tree/main/sales) | วิเคราะห์ลูกค้า เตรียมประชุม และจัดการโอกาสขาย |
| [Customer Support](https://github.com/anthropics/knowledge-work-plugins/tree/main/customer-support) | คัดกรองทิกเก็ต ร่างคำตอบ และจัดฐานความรู้ |
| [Product Management](https://github.com/anthropics/knowledge-work-plugins/tree/main/product-management) | ข้อกำหนดผลิตภัณฑ์ Roadmap และวิจัยผู้ใช้ |
| [Marketing](https://github.com/anthropics/knowledge-work-plugins/tree/main/marketing) | เนื้อหา แคมเปญ และคู่แข่ง |
| [Legal](https://github.com/anthropics/knowledge-work-plugins/tree/main/legal) | ร่างและตรวจสัญญา NDA และข้อมูล compliance สำหรับผู้เชี่ยวชาญทบทวน |
| [Finance](https://github.com/anthropics/knowledge-work-plugins/tree/main/finance) | กระทบยอด วิเคราะห์งบ และเตรียมหลักฐาน audit |
| [Data](https://github.com/anthropics/knowledge-work-plugins/tree/main/data) | SQL วิเคราะห์ข้อมูล และ Dashboard |
| [Enterprise Search](https://github.com/anthropics/knowledge-work-plugins/tree/main/enterprise-search) | ค้นข้อมูลจากอีเมล แชต และเอกสารที่มีสิทธิ์ |
| [Bio Research](https://github.com/anthropics/knowledge-work-plugins/tree/main/bio-research) | ค้นวรรณกรรมและจัดข้อมูลวิจัยชีวภาพ |
| [Cowork Plugin Management](https://github.com/anthropics/knowledge-work-plugins/tree/main/cowork-plugin-management) | สร้างและปรับปลั๊กอินให้เหมาะกับองค์กร |
| [Engineering](https://github.com/anthropics/knowledge-work-plugins/tree/main/engineering) | รีวิวโค้ด สถาปัตยกรรม เหตุขัดข้อง และเอกสารเทคนิค |
| [Operations](https://github.com/anthropics/knowledge-work-plugins/tree/main/operations) | SOP กระบวนการ ผู้ขาย การเปลี่ยนแปลงและ compliance |
| [Human Resources](https://github.com/anthropics/knowledge-work-plugins/tree/main/human-resources) | สรรหา onboarding และนโยบาย HR |
| [Design](https://github.com/anthropics/knowledge-work-plugins/tree/main/design) | UX/UI, design system และ accessibility |
| [Small Business](https://github.com/anthropics/knowledge-work-plugins/tree/main/small-business) | เวิร์กโฟลว์ธุรกิจขนาดเล็ก |
| [PDF Viewer](https://github.com/anthropics/knowledge-work-plugins/tree/main/pdf-viewer) | เปิดและทำหมายเหตุใน PDF |

แนะนำสำหรับ ITD และงาน ISO: Operations + Engineering + Data + Productivity + Enterprise Search โดยเลือกเฉพาะงานและตรวจสิทธิ์ก่อนเชื่อมระบบจริง; ไม่ใช้แทน QA หรือผู้อนุมัติ ไม่เปิด MCP/เชื่อมข้อมูลบริษัทจากคลังนี้

อัปเดต: ตรวจ [Marketplace และไฟล์ manifest ต้นทาง](https://github.com/anthropics/knowledge-work-plugins/blob/main/.claude-plugin/marketplace.json) ก่อนเลือกติดตั้งรายปลั๊กอินผ่าน Cowork หรือ Claude Code; ตรวจคำสั่ง hooks และ MCP ก่อนอนุญาต

<a id="development"></a>
## พัฒนาโค้ดและวิธีทำงาน

| ชื่อ | งานที่เหมาะ | สถานะ |
|---|---|---|
| [Matt Pocock Skills](https://github.com/mattpocock/skills) | ออกแบบงาน แตกโจทย์ และ TDD | ตั้งค่า Claude Code จาก marketplace ทางการ |
| [Superpowers](https://github.com/obra/superpowers) | วางแผน ลงมือ ทดสอบ และทบทวนโค้ด | ตั้งค่า Claude Code จาก marketplace ทางการ |
| [Ponytail](https://github.com/DietrichGebert/ponytail) | ลดความซับซ้อนและเลือกวิธีที่เรียบง่าย | อ้างอิง · [คู่มือต้นทาง](https://github.com/DietrichGebert/ponytail/blob/main/INSTALL.md) |
| [Caveman](https://github.com/JuliusBrussee/caveman) | ตอบให้สั้นลง | อ้างอิง · คลังนี้ไม่ได้ตั้ง local proxy |

<a id="source-review"></a>
## อ่านซอร์สและทำความเข้าใจแอป

- [Explain App Source](skills/explain-app-source/SKILL.md) — **มีไฟล์ในคลัง** สรุปโครงสร้างและตามฟีเจอร์จากหน้าจอไปถึงส่วนประมวลผล พร้อมอ้างไฟล์และบรรทัด แบบอ่านอย่างเดียว ไม่แตะไบนารีและไม่เปิด MCP

<a id="release"></a>
## ตรวจแอปก่อนปล่อย

- [Release Preflight](skills/release-preflight/SKILL.md) — **มีไฟล์ในคลัง** สำหรับตรวจซอร์สเชิงป้องกันและ smoke test ใน staging ที่ได้รับอนุญาต จาก [AI ฟรี EP.46](https://www.youtube.com/shorts/L2zrtkGWoGQ)
- **อ้างอิงเครื่องมือ:** [Playwright MCP](https://github.com/microsoft/playwright-mcp) ทดสอบหน้าจอ · [Playwright library](https://github.com/microsoft/playwright) บันทึกเดโมเว็บและเฟรมสำหรับงานวิดีโอ · [Ref Link](https://www.facebook.com/reel/29501601579471516/?fs=e&fs=e) · [Supabase MCP](https://supabase.com/docs/guides/ai-tools/mcp) ตรวจโปรเจกต์ทดสอบแบบอ่านอย่างเดียว · [safe-anything](https://github.com/erkamyaman/safe-anything) สแกนซอร์ส · [Context7](https://github.com/upstash/context7) เปิดเอกสารไลบรารี ไม่ได้เปิดหรือเชื่อม MCP จากคลังนี้

| ชื่อ | นิยาม | ประเภทและข้อควรระวัง |
|---|---|---|
| [Promptfoo](https://github.com/promptfoo/promptfoo) | สร้างชุดประเมิน prompt, model และ agent รวมถึงการทดสอบความปลอดภัยในระบบที่ได้รับอนุญาต | อ้างอิง ยังไม่ติดตั้ง · ใช้ข้อมูลทดสอบสังเคราะห์ใน staging ของตนเอง ตรวจปลายทางข้อมูลและค่าใช้จ่าย · [คลิป Dotpan](https://www.facebook.com/reel/1747149056350697) |
| [Keploy](https://github.com/keploy/keploy) | สร้าง API integration tests และ mocks จาก request traces | อ้างอิง ยังไม่ติดตั้ง · ใช้เฉพาะสภาพแวดล้อมทดสอบ แยกข้อมูลจริงและปกปิดข้อมูลอ่อนไหวก่อนเก็บ traces · [คลิป Dotpan](https://www.facebook.com/reel/1747149056350697) |
| [Mobile Agent Testers](https://github.com/pierridotite/mobile-agent-testers) | ทดสอบแอป iOS และ Android แบบหลาย Agent พร้อมกันด้วย emulator หรือ simulator และรายงานบั๊กพร้อมภาพ | อ้างอิง ยังไม่ติดตั้ง · ตรวจค่า model และ CI, ใช้ข้อมูลจำลองและตรวจรายงานกับผลทดสอบจริง · [Ref Link](https://www.facebook.com/share/r/1GhL4cg75c/) |

<a id="creative"></a>
## เกม 2D และพิกเซลอาร์ต

- **พอร์ตเกม PS2:** [console-skill](https://github.com/Jakeschincariol/console-skill) — **อ้างอิง ไม่ได้ติดตั้ง** ชุด 11 สกิลสำหรับพอร์ตเกม PS2 ที่มีสิทธิ์ใช้ไปยัง PC เช่น กราฟิก เสียง จอย ระบบเซฟ และทดสอบการเล่น ตรงกับชื่อบทบาททั้ง 11 ที่ขึ้นใน [คลิป LazyProductive](https://www.facebook.com/share/r/19q7j8xbUF/) เป็นงานพอร์ตเกมเดิม ไม่ใช่สกิลสร้างเกมใหม่แบบ pixelcore

- [pixelcore](https://github.com/xikhar/pixelcore) — **อ้างอิง · รอยืนยันว่าเป็นตัวในคลิป** สกิลทำเกม 2D และแอนิเมชันพิกเซลอาร์ต มีเอ็นจินและเครื่องมือเรนเดอร์ในชุด [ดูคู่มืออัปเดตของผู้สร้าง](https://github.com/xikhar/pixelcore#install)
- [คลิป Triple Next](https://youtube.com/shorts/H5CjM-pAy3E?si=6BzHC8KcDaVwGrqV) อธิบายงานเกมและแอนิเมชันพิกเซล แต่คำอธิบายและคอมเมนต์ที่เปิดอ่านไม่ได้ระบุชื่อ repo จึงยังไม่ถือว่า pixelcore เป็นตัวเดียวกัน และยังไม่ได้ติดตั้ง

<a id="gamedev-agent-skills"></a>
### พัฒนาเกม 2D/3D และ Playtest — GameDev Agent Skills

- [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) — **อ้างอิง ไม่ได้ติดตั้ง** ตรวจต้นทางแล้ว: คลัง 82 สกิล รองรับ 12 เอนจิน รวมถึง Godot, Unity, Unreal และ three.js ใช้กับ Claude Code, Codex และ Cursor
- เลือกตามงานจาก [สารบัญต้นทาง](https://github.com/gamedev-skills/awesome-gamedev-agent-skills#catalog): `router` เลือกสกิลตามเอนจินเดิม, `game-loop` ทำต้นแบบและทดสอบ, `game-docs` ดูแลเอกสารออกแบบ, `create-game-assets` จัดสไตล์ภาพ, `game-ai` ช่วยด้าน NPC และการหาเส้นทาง, `game-ui-ux` ดูแล HUD และ `performance-optimization` ช่วยวัดและปรับประสิทธิภาพ
- สำหรับ RTS: เริ่มจาก GDD ที่ยืนยันแล้วและเลือกสกิลเฉพาะเอนจินที่โปรเจกต์ใช้จริง; การเล่นหลายคนและการทดสอบต้องมีกรณีตรวจเฉพาะโปรเจกต์ ไม่ถือว่าชุดนี้สร้างเกม RTS ให้เสร็จเอง คงข้อกำหนดเดิมและจำกัดรอบทดสอบก่อนใช้ Game Loop
- วิธีอัปเดต: เก็บลิงก์ต้นทางและเลือกเฉพาะสกิลที่ผ่านการตรวจเมื่อจะใช้ ไม่เพิ่มปลั๊กอินหรือแก้การตั้งค่าโปรเจกต์จากคลังนี้

| ชื่อ | นิยาม | ประเภทและข้อควรระวัง |
|---|---|---|
| [Clay Engine](https://clayengine.com/) | เอนจินเกม Native 2D/3D แบบ code-first ให้ AI Agent ช่วยสร้างฉาก โมเดล แอนิเมชัน UI และ playtest; รองรับ Windows, macOS, Linux และ TypeScript ผ่าน API ของ Clay | อ้างอิง ยังไม่ติดตั้ง · ผู้พัฒนาระบุใช้ฟรีและไม่มีส่วนแบ่งยอดขาย แต่ตรวจ Terms และค่า AI แยกก่อนใช้งาน; เป็นเอนจินใหม่ ไม่รับประกันความเข้ากันได้กับโค้ด Three.js หรือโปรเจกต์เดิม ควรทดลองในโปรเจกต์แยก · [Docs](https://docs.clayengine.com/) · [Terms](https://clayengine.com/terms) · [คลิป Yo Lets AI](https://www.youtube.com/shorts/Yyk_dZDOkXY) |
| [Agent Sprite Forge](https://github.com/0x0funky/agent-sprite-forge) | ชุด Skills สร้าง Pixel Art, ตัวละคร Sprite animation และแผนที่; สามารถสร้างเกม HTML แบบ HD-2D, Side-Scroller และ Top-Down พร้อมส่งออก Asset ไป Godot 4, Aseprite และ Tiled | อ้างอิง ยังไม่ติดตั้ง · HD-2D และ Side-Scroller บางโหมดต้องมี Blender 4.2+; วิดีโอต้องมี FFmpeg ตามต้นทาง; ตรวจสิทธิ์ Asset และค่าโมเดลก่อนใช้ ไม่ใช่เอนจินเกมเต็มรูปแบบ · [คลิปต้นทาง](https://www.facebook.com/reel/1886643959328500/) |
| [pixelfx](https://github.com/patch-gg/pixelfx) | คลังเอฟเฟกต์ Pixel Art จากโค้ด พร้อม Skill สำหรับสร้าง VFX และส่งออก sprite sheets สำหรับเกม | อ้างอิง ยังไม่ติดตั้ง · ตรวจสิทธิ์สื่อ ทดลองเอฟเฟกต์หนึ่งตัวใน engine เดิมก่อนใช้จริง · [Ref Link](https://www.facebook.com/share/r/1GhL4cg75c/) |

<a id="game-assets"></a>
### สร้าง Game Assets — ภาพ 2D/3D, วัสดุ และเสียง (uilianks)

ตรวจ GitHub ต้นทางครบทั้งห้าชุด: เก็บเป็น **อ้างอิง ไม่ได้ติดตั้งหรือทดสอบ CLI**

| เครื่องมือ | งาน | ผลลัพธ์ที่ต้นทางรองรับ |
|---|---|---|
| [pxl](https://github.com/uilianks/pxl) | ภาพพิกเซลและแอนิเมชัน | PNG, GIF, sprite strip; fork จาก [claude-pxl](https://github.com/crsolver/claude-pxl) |
| [vex](https://github.com/uilianks/vex) | ภาพเวกเตอร์ 2D และแอนิเมชัน | SVG, PNG, sprite atlas |
| [kiln](https://github.com/uilianks/kiln) | โมเดล low-poly/voxel | GLB และภาพเรนเดอร์ Blender |
| [loom](https://github.com/uilianks/loom) | พื้นผิว seamless และวัสดุ PBR | แผนที่สี ความขรุขระ normal และอื่น ๆ |
| [chirp](https://github.com/uilianks/chirp) | เพลงและเสียงประกอบเกม | WAV, OGG, เพลงวนซ้ำ และ audio sprite |

สำหรับเกม RTS พิกเซล 3D: แนะนำทดลอง kiln กับโมเดลอาคารหนึ่งชิ้น, pxl กับไอคอนหรือ sprite ตัวอย่าง, loom กับพื้นผิว และ chirp กับเสียง UI ก่อนรวมเป็นชุดใหญ่; ใช้ vex สำหรับ UI เวกเตอร์ตามความเหมาะสม ตรวจขนาด สไตล์ ความคมและการนำเข้าเอนจินจริง ไม่ใช่เปลี่ยนเอนจินเกมหรือ GDD เดิม

วิธีอัปเดต: อ่าน README และ SKILL.md จากแต่ละ repo; ตรวจ dependencies และสิทธิ์ก่อนติดตั้งเฉพาะงาน

<a id="sop-documentation"></a>
## SOP & Documentation — คู่มือการทำงานและเอกสารคุณภาพ

- [Thai Org SOP Writer](skills/thai-org-sop-writer/SKILL.md) — **มีไฟล์ในคลัง** ร่างและปรับ SOP ภาษาไทยด้วยโครงสร้าง 7 หัวข้อแบบสอนงานจริง เขียนกระชับ ใช้คำกริยาและเงื่อนไขถ้า…ให้… พร้อมเช็กลิสต์ก่อนจบงาน ไม่สมมติขั้นตอนหรือผู้อนุมัติที่ไม่มีข้อมูล
- รองรับแนวทางร่างและตรวจความครบถ้วนเบื้องต้นสำหรับ **ISO 9001** (ระบบคุณภาพ), **ISO 13485** (เครื่องมือแพทย์), **ISO/IEC 17025** (ห้องปฏิบัติการทดสอบ/สอบเทียบ), และ **ISO/IEC 27001** (ความมั่นคงสารสนเทศ) โดยแยกตารางเทียบข้อกำหนดตามฉบับและขอบเขตจริง พร้อมลิงก์ไปยัง ISO ใน SKILL.md ไม่ใช่การรับรองความสอดคล้อง ให้ QA/เจ้าของมาตรฐานทบทวนก่อนออกใช้

<a id="discovery"></a>
## ค้นหาสกิลใหม่

- [Find Skills จาก Vercel](https://github.com/vercel-labs/skills/blob/main/skills/find-skills/SKILL.md) — **อ้างอิง** ค้นหาสกิลตามงานที่ต้องทำ ตรวจเจ้าของและสิทธิ์ของสกิลก่อนติดตั้ง

```sh
npx skills add vercel-labs/skills --skill find-skills -a claude-code
npx skills find "คำค้น"
npx skills update
```

เรียกจากโปรเจกต์ที่ต้องการ ไม่ต้องใส่ -g ถ้าไม่ต้องการใช้ทุกโปรเจกต์ คำสั่ง update ใช้กับสกิลที่ลงผ่าน Skills CLI ไม่ใช่ปลั๊กอิน Claude Code

<a id="updates"></a>
## วิธีใช้และอัปเดต

1. **สกิลในคลัง:** ดู [วิธีเพิ่มและอ้างอิงสกิล](skills/README.md) เก็บไฟล์ในรูปแบบ skills/<ชื่อสกิล>/SKILL.md
2. **ปลั๊กอิน Claude Code:** เปิด repo นี้แล้วตรวจ /plugin ถ้าแอปถาม ให้ตรวจปลั๊กอินก่อนอนุมัติ [ไฟล์ตั้งค่า](.claude/settings.json) ระบุเฉพาะ Matt Pocock Skills กับ Superpowers ปกติ marketplace ทางการเปิด auto-update; หากต้องการอัปทันทีให้เลือก **Installed → Update now** แล้วใช้ /reload-plugins หรือเริ่มเซสชันใหม่ [คู่มือ Claude Code](https://code.claude.com/docs/en/plugins/install)
3. **Ponytail และ Caveman:** เลือกติดตั้งเฉพาะโปรเจกต์ที่ต้องการและตรวจ hooks ก่อนเปิดใช้ หากต้องการอัปเดตเองให้ใช้ /plugin → **Marketplaces → Update marketplace** หรือเปิด auto-update เป็นราย marketplace
4. **โปรเจกต์อื่น:** การตั้งค่าของคลังนี้ไม่ส่งต่ออัตโนมัติ ให้ผสานเฉพาะรายการที่ต้องการกับการตั้งค่าเดิม อย่าทับไฟล์เดิมทั้งไฟล์

<a id="visual-communication"></a>
## สื่อสารด้วยภาพและรีวิวงาน

- [Show Me — HumanLayer](https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md) — **อ้างอิงสกิล** สำหรับอธิบายด้วยภาพ เช่น ไดอะแกรม โครงสร้างไฟล์ และตัวอย่าง HTML แบบสั้น เรียกเมื่อต้องการให้แสดงภาพประกอบ ไม่ได้ติดตั้งในคลังนี้
- ที่มา: [Reel ของ spksoft](https://www.facebook.com/share/v/1A9JS9q4rq/) อ้างถึง [ทอล์ก 12 Rules for a Software Factory ของ Dex Horthy](https://ai.engineer/talks/-NFMsM2y0Vk-12-rules-software-factory-that-doesnt-ship) ซึ่งพูดถึง Show Me โดยตรง ตัวทอล์กเป็นแนวทางทำงาน ไม่ใช่สกิลที่ต้องติดตั้งทั้งชุด

<a id="mengto-skills"></a>
## ออกแบบเว็บ 3D เกม และวิดีโอ: Meng To Skills

- [MengTo/Skills](https://github.com/MengTo/Skills) — **ยืนยันว่าตรงกับคลิป · อ้างอิง ไม่ได้ติดตั้ง** คลังสกิลสำหรับ Codex, Claude Code และ Cursor จาก [คลิปไม่ใช่ข่าวสด](https://youtube.com/shorts/iPw9WTogROw?si=Ui41vPzO2c0uhlMI)
- **เว็บและ UI:** [ชุด Cinder Flight](https://github.com/MengTo/Skills#cinder-flight-landing-page-skills) สำหรับหน้าเว็บและเอฟเฟกต์ภาพ · **3D/Three.js:** [ชุด Room 07](https://github.com/MengTo/Skills#room-07--five-threejs-skills) สำหรับฉากและวัตถุโต้ตอบ
- **เกม 2D และพิกเซลอาร์ต:** [ชุด Halcyon](https://github.com/MengTo/Skills#halcyon-pixel-game-skills) สำหรับเกม พิกเซลเชดเดอร์ และฉากหลังเคลื่อนไหว · **วิดีโอ:** [Plan a YouTube Tutorial](https://github.com/MengTo/Skills/blob/main/agent-skills/video-editing/plan-youtube-tutorial/SKILL.md) สำหรับวางบทและสตอรีบอร์ด
- วิธีใช้และอัปเดต: เปิด [สารบัญสกิลต้นทาง](https://github.com/MengTo/Skills/tree/main/agent-skills) แล้วเลือกอ่านเฉพาะ `SKILL.md` ที่ตรงงาน ลิงก์อ้างอิงตามต้นทาง จึงไม่ต้องคัดลอกหรือซิงก์ทั้งชุด

<a id="lead-research"></a>
## การตลาดและหา lead

- [Sellbird (เดิมชื่อ Harvey)](https://github.com/ethanplusai/sellbird) — **ยืนยันว่าตรงกับคลิป · อ้างอิง ไม่ได้ติดตั้ง** [Reel ของ Kamchai](https://www.facebook.com/reel/984434624221483/?fs=e&fs=e) แสดงชื่อ repo `ethanplusai/harvey` และ README ต้นทางยืนยันว่าเปลี่ยนชื่อเป็น Sellbird เป็นแอปหา lead และ outreach ไม่ใช่ SKILL.md เดี่ยว
- คลังนี้ไม่ได้เปิดระบบส่งอีเมล เชื่อมบัญชี หรือเก็บรายชื่อ ใช้เป็นแหล่งอ้างอิงเท่านั้น

## สัญญาอนุญาต

ไฟล์ที่เขียนเองในคลังนี้ใช้สัญญาอนุญาต [MIT](LICENSE) ส่วนสกิลและเครื่องมือที่อ้างอิงภายนอก เป็นไปตามสัญญาอนุญาตของต้นทาง
