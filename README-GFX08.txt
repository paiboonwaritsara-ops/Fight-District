FIGHT DISTRICT v0.8.0 | GFX-08 Performance Lab
Base: GFX-07 v0.7.0

ติดตั้ง: แตก ZIP แล้วอัปโหลด fight-gfx08.html และ README-GFX08.txt ลง main ของ Fight-District โดยไม่ลบไฟล์เดิม
Upload: https://github.com/paiboonwaritsara-ops/Fight-District/upload/main
Test after deploy: https://paiboonwaritsara-ops.github.io/Fight-District/fight-gfx08.html?v=0.8.0
Commit: GFX-08 - Add performance presets and fixed-step simulation v0.8.0

โหมดมือถือ: 30 FPS, 480x270, อนุภาคสูงสุด 48, ลดรายละเอียด/ปิดแสงและของตกแต่ง
โหมดสมดุล: 60 FPS, 640x360, อนุภาคสูงสุด 100
โหมด PC: 60 FPS, 640x360, อนุภาคสูงสุด 180
ปรับความละเอียด 50/75/100% และเป้าหมาย 30/60 FPS แยกได้
การจำลองใช้ fixed step 60 Hz, ความเร็ว 0.5x ยังทำงานตามเดิม
แคชฉากรวมแสงและข้ามการวาดนักสู้ที่อยู่นอกขอบกล้องเผื่อ 100 หน่วย (ยังจำลอง AI)
พักเกมด้วยปุ่มหรือเมื่อแท็บถูกซ่อน; สถิติ FPS วัดจากการวาดจริงของเบราว์เซอร์และอาจแกว่ง

ตรวจรับ: เปิดเกม, สลับ 3 preset, ปรับ FPS, ปรับ resolution, ดูสถิติ, พัก/เล่นต่อ, สลับแท็บ, เดิน/หมัด/เตะ, จับ/ทุ่ม, แต่งตัว, ซูม/สลับฉาก, ไม่มีจอดำ
ผลทดสอบ Chromium: จำลอง callback 60 Hz เป็นเวลา 2 วินาที ได้ตำแหน่ง X 466 เท่ากันทั้ง 3 preset; วาดประมาณ 30/60/60 FPS และจำลอง 60 Hz; หมัดหัก 12 HP หนึ่งครั้ง; ทุ่มหัก 28 HP; จำกัดอนุภาคมือถือ 48; แคชไม่สร้างซ้ำเมื่อไม่เปลี่ยนฉาก; พักเกมแล้วไม่เคลื่อนไหว; แต่งตัวได้; ไม่พบ pageerror ในชุดทดสอบ
ผลนี้ไม่ใช่การวัดประสิทธิภาพบน iPad/Android/PC ของผู้ใช้ และยังไม่ได้เผยแพร่ GitHub Pages
