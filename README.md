# VEINBREAKER 2.0 "Deep Strata" — Idle Deep Mine

เกม idle/incremental แนวขุดเหมืองแบบเล่นยาว ขุดแร่ หลอมแท่งทะลุ 12 ชั้นแร่ พิชิต Warden และทุบเสา Obelisk เพื่อเริ่มรอบใหม่ ไม่มี dependency ภายนอก ไม่โหลดฟอนต์/รูป/ไลบรารีจากเน็ต ออฟไลน์ได้ในไฟล์เดียว และเซฟเก็บในเบราว์เซอร์ของผู้เล่นเท่านั้น

## เปิดเล่น

- **ออนไลน์ (มือถือ/iPhone/คอม):** เปิด `https://xdkixx.github.io/` ใน Safari หรือเบราว์เซอร์แล้วกดแชร์ > เพิ่มไปที่หน้าจอโฮม ไอคอนจะขึ้นเหมือนแอป เปิดเต็มจอ
- **ออฟไลน์:** เปิดไฟล์ `dist\veinbreaker.html` ด้วยเบราว์เซอร์โดยตรง (ไฟล์เดียวจบ ไม่ต้องต่อเน็ต ไม่ต้องใช้เซิร์ฟเวอร์) หรือดับเบิลคลิก `play.cmd`
- **โหมดผู้พัฒนา (แยกไฟล์ใน `src/`):** รัน `node tools/serve.mjs` หรือ `start.cmd` แล้วเปิด `http://localhost:8123/`

## ฟีเจอร์หลัก 2.0

1. **Deep Strata 12 ชั้นแร่:** ทุก 5 เลเวล Obelisk คือหนึ่งชั้น (Copper Cut ถึง Obelisk Heart) แต่ละชั้นมีแร่ประจำตัว กราฟิกสีเฉพาะ ค่าแร่ และ trait พิเศษ เช่น +power, +smelt, +bomb, +dust, +offline, +shards, +relic หลังจากชั้นที่ 12 จะเข้าสู่ Abyssal Layers ที่สร้างต่อเนื่องไม่จบ
2. **Warden ศัตรูประจำชั้น:** Obelisk เลเวลหาร 5 ลงตัวจะเป็น Warden HP สูงกว่า เวลาสู้ยาวกว่า และทุบ Quake ดาเมจลดลง ชนะแล้วได้ dust เพิ่มและ relic แน่นอน
3. **12 แร่ + Ore Mastery:** ขุดสะสมแร่แต่ละชนิดครบเป้าได้เลเวล mastery เพิ่มมูลค่าแร่นั้นถาวร
4. **อัปเกรด 7 สาย:** Pickaxe, Vein Mapping, Furnace, Ore Drone, Bomb Lab, Assay (+มูลค่าแร่ ปลดที่ Obelisk 8) และ Lantern (+ผลจาก Obelisk ปลดที่ Obelisk 15) ทุก 10 เลเวลคูณผลผลิต x2
5. **บอมบ์ 4 แบบ:** Dynamite, Frenzy Charge, Quake, Crucible ใช้ระหว่างสู้ได้จากแถบ Quick bombs
6. **Foreman's Orders:** มี 3 ใบพร้อมกัน ทำภารกิจขุด/สู้/บอมบ์/ล่าหนอน/ทุบ Warden แล้วรับ ingots + star dust กด Claim all ได้ รายการไม่หายตอนรีเบิร์ธ
7. **รีเบิร์ธ (Prestige):** ปลดล็อกเมื่อชนะ Obelisk 5 แลก runIngots เป็น shards แล้วซื้อ perk ถาวร (Might, Fortune, Insight, Automation, Deep Core, Prospector, Lorekeeper)
8. **Stars (Obelisk 8), Pets (Obelisk 12), Relics:** ของสุ่มจาก Obelisk/Warden ซ้ำแล้วทบกันแบบมีเพดาน และมี **Relic Forge** หลอม relic ครบ 3 ชิ้นระดับเดียวกันเป็นระดับถัดไป (มีปุ่มยืนยันสองขั้น)
9. **รางวัลความสำเร็จ 30 อย่าง:** ได้ +2% power และ ore ถาวร
10. **ออฟไลน์:** กลับมาแล้วได้รายได้ย้อนหลัง เริ่มต้น 55% ของอัตราปกติ สูงสุด 8 ชม. ต่อยอดด้วยอัปเกรด Drone, perk Deep Core, relic และ trait ชั้นแร่

## การเล่นบนมือถือ

- เลย์เอาต์ออกแบบมือถือก่อน: แถบเมนูล่าง 5 ปุ่ม (Mine, Upgrades, Obelisk, Orders, More) และ More sheet รวมอีก 8 แท็บ (Layers, Bombs, Prestige, Stars, Pets, Relics, Awards, Stats)
- ปุ่มแตะทุกปุ่มสูงอย่างน้อย 44px ปุ่ม STRIKE THE VEIN กดค้างขุดต่อเนื่องได้ กันการเด้งเมนูคัดลอกข้อความและกันซูมตอนแตะเร็ว
- รองรับขอบจอมีรอยบาก/Dynamic Island และแถบล่างของ iPhone (safe-area) ทั้งแนวตั้งและแนวนอน รวมถึงโหมดเพิ่มไปที่หน้าจอโฮม
- จอคอมตั้งแต่ 960px ขึ้นไปใช้แถบแท็บด้านบน 12 แท็บพร้อมแถบ Field Log ด้านขวา

## เซฟ

- เซฟอัตโนมัติใน localStorage ของเบราว์เซอร์ทุก 5 วินาที และตอนสลับแท็บ/ปิดหน้าเว็บ
- ใช้คีย์ `veinbreaker.save.v1` โดยภายในเป็นเวอร์ชัน 2 (เซฟ v1 เดิมอัปเกรดอัตโนมัติ ไม่ต้องเริ่มใหม่)
- แท็บ **Stats:** Export / Import ไฟล์เซฟ, Reset (ยืนยันก่อน)
- เซฟอยู่แยกตามเครื่องและเบราว์เซอร์ ไม่มีบัญชี ไม่มีเซิร์ฟเวอร์ Cloud ถ้าย้ายเครื่องให้ใช้ Export/Import
- บน iPhone แนะนำเพิ่มไปที่หน้าจอโฮมและ Export เซฟเก็บไว้เป็นระยะ เพราะ Safari อาจล้างข้อมูลเว็บที่ไม่ได้เปิดนานหลายวัน และโหมดส่วนตัวไม่เก็บเซฟ

## คำสั่งสำหรับพัฒนา

```powershell
node --test tests/                       # ชุดทดสอบ v1 + v2 (39 tests)
node tools/build.mjs                     # สร้าง dist/veinbreaker.html ไฟล์เดียว (inline CSS/JS ทั้งหมด)
node tools/sim-playstyles.mjs 15         # จำลองสไตล์ casual vs speedrun 15 นาที
node tools/sim-long.mjs 15 60 360        # จำลองยาว 15/60/360 นาที เทียบเป้าหมายสมดุล
node tools/serve.mjs                     # เปิดเซิร์ฟเวอร์ dev ที่ localhost:8123
```

## ผลจำลองสมดุลล่าสุด (seed คงที่, บอท heuristic)

| เวลา | Casual | Speedrun |
|---|---|---|
| 15 นาที | Obelisk 7 (Iron Galleries), prestige 0 | Obelisk 9 (Iron Galleries), prestige 0 |
| 60 นาที | Obelisk 19 (Gold Vault), prestige 3 | Obelisk 24 (Obsidian Fissure), prestige 8 |
| 6 ชั่วโมง | Obelisk 34 (Crystal Sanctum), prestige 19 | Obelisk 60 (Obelisk Heart) ที่ ~5 ชม. 51 น., prestige 44 |

หมายเหตุ: ตัวเลขนี้เป็นผลของบอทใน simulator ไม่ใช่การรับประกันเวลาของผู้เล่นจริง และ casual 60 นาทีเกินเป้าที่วางไว้ 1 ระดับ

## การปรับสมดุลจากสเปกเดิม (หลังทำ sim)

- `obeliskHp` ใช้ 250 × 1.70^(L-1) และรางวัลชนะใช้ 0.08 × fightHp เพื่อให้การขุดมีน้ำหนักและไม่ข้ามชั้นเร็วเกิน
- อัปเกรด Assay ใช้ base 50,000 growth 1.8 (ผล +10% ต่อเลเวล) เพราะราคาเดิมถูกเกินจนรายได้พุ่งหลายชั้นในไม่กี่นาที
- Order reward: ingots = 7 วินาทีของรายได้, dust = floor(1 + bestLevel/12)
- Warden dust ×1.75 และ Lootbug ให้ ingots 18 วินาทีของรายได้
- ค่าอื่น (ตาราง 12 ชั้น, mastery, perk/star/pet/relic, forge cost, relicChance, shardGain) คงตามสเปก `design/v2-plan.md`

## โครงสร้างไฟล์

```
index.html            หน้าเว็บโหมด dev + meta สำหรับ iPhone (safe-area, apple-touch-icon)
css/style.css         เลย์เอาต์พื้นฐานแบบ mobile-first
design/theme.css      เลเยอร์ธีม "Deep Strata" (โหลดทับ style.css)
design/notes.md       โน้ตงานออกแบบ v2
design/v2-plan.md     สเปก 2.0 ฉบับทางการ
design/icon-180.png   ต้นฉบับไอคอนหน้าจอโฮม (ฝังเป็น data URL ใน index.html)
src/main.js           บูตเกม ลูปเวลา 100ms และผูกปุ่ม
src/state.js          รูปร่างเซฟ v2 + normalize (อัปเกรดเซฟ v1)
src/content.js        ข้อมูล strata, upgrade, bomb, perk, star, pet, relic, order, achievement
src/economy.js        สูตรกำลังผลิต/ดาเมจ/รางวัล/ราคา/prestige/stratum
src/actions.js        การกระทำ: ขุด, ซื้อ, บอมบ์, สู้, ชนะ, order, forge, prestige, perk/star
src/loop.js           tick, automation, auto-buy, lootbug, offline
src/format.js         จัดรูปแบบตัวเลข
src/art.js            ภาพ SVG inline แยกสีตามชั้นแร่ + หน้ามงกุฎ Warden
src/ui.js             วาด 12 แท็บ, nav, More sheet, log/toast
src/save.js           บันทึก/โหลด localStorage + export/import
tools/                serve, build, sim, sim-playstyles, sim-long
tests/                economy, loop, perks, v2
qa/                   รายงาน QA และรูปหน้าจอ
dist/veinbreaker.html เกมไฟล์เดียวพร้อมเล่น (ไม่ต้องใช้ไฟล์อื่น)
```

## ทีมที่ช่วยทำ

หัวหน้า (ประสาน/วางระบบ/UI มือถือ/ปรับสมดุล) · อำนวยการ (ทวนแผน/ความเสี่ยง/รีวิวสมดุล) · ออกแบบ (ธีม Deep Strata + ภาพ SVG v2) · โปรแกรมเมอร์ (logic 2.0, ตัวสร้างไฟล์เดียว, ตัวจำลอง, เทสต์) · QA Tester (ทดสอบก่อนส่ง)
