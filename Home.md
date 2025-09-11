<img width="1028" height="774" alt="OccurrenceMap" src="https://github.com/user-attachments/assets/1caa304f-ef54-497d-9cf4-00828be151ad" />

HFMD physical map visualization

docker image นี้ ใช้เพื่อ
1) สร้าง local nucleotudes sequences database (NCBI BLAST database)
2) ค้นหา related sequences ในฐานข้อมูลจากข้อ 1) ด้วย query sequence จาก user (user provide query sequence และอัพโหลดให้กับระบบ)
3) ค้นหา Metadata ของ related sequences ที่คล้ายคลึงกับ query sequence ในข้อ 2)
4) ค้าหา Metadata ของ sequences ที่ดาวน์โหลดได้จากฐานข้อมูล NCBI โดยใช้ Keyword เช่น G6P9,G1P8 เป็นต้น
5) plot ตำแหน่งของ sequence ที่มีความใกล้เคียง(sequence similarity)กับ query sequence ในข้อ 2) หรือ target genotype (เช่น G6P9, G1P[8]) บนแผนที่โลก หรือเฉพาะกรอบพื้นที่ที่กำหนด โดยใช้ข้อมูลจาก metadata จาก NCBI และ/หรือ แหล่งข้อมูลอื่นๆ โดยมีการแสดงจำนวนที่พบในแต่ละพื้นที่ รวมถึงความห่างของช่วงเวลาที่พบเชื่อนั้นๆ ในแต่ละพื้นที่กับเวลาปัจจุบัน(แสดงด้วยสี เพื่อให้เห็นว่าแต่ละ record พบมานานแค่ไหนแล้ว) 

โดยการแสดงผลนี้มุ่งหวังให้เห็นการระบาดหรือการอุบัติซ้ำได้โดยง่าย หรือหากเป็นเชื้อที่ไม่เคยพบมาก่อนก็จะเห็นได้ง่าย
เพื่อนำไปสู่การเฝ้าระวังและจัดการในด้านอื่นๆ ต่อไป

Future function
1) Automatic Database update (both sequences and metadata)
2) Instant Phylogenetic Tree Construction from query sequence(s) and related sequences in local database
3) แสดงผลแบบอื่นๆ เช่นเปรียบเทียบหลายๆ gnotypes, เปียบเทียบระหว่างสถานที่
4) Infer transmission route

จุดเด่น
1) Comfortability: ผู้ใช้งานไม่จำเป็นต้องติดตั้งโปรแกรม ไม่ต้องสร้างฐานข้อมูล หรือรวมรวมผลการค้นหาจากฐานข้อมูลต่างๆ เพื่อนำมาสร้างแผนภาพเอง
2) Speed & Stability: การใช้งานรวดเร็ว(ในด้าน computer network) เนื่องจากไม่ต้องเชื่อมต่อ internet ไปยังต่างประเทศเพื่อใช้งาน blast เพราะโปรแกรมและฐานข้อมูลที่จำเพาะต่อเชื้อ HFMD ถูกจัดเตรียมไว้บนเครื่องที่อยู่ในเครือข่ายภายในประเทศอยู่แล้ว นอกจากนี้การใช้งาน ncbi database และ service อื่นๆ มักมีการจำกัดการใช้งานเช่นจำนวน CPU หรือจำนวน query sequences ในการค้นหาแต่ละครั้ง หากในหน่วยงานมีการใช้งานมากในช่วงเวลาใกล้ๆกัน ระบบของ ncbi จะลด qouta ในการใช้งานโดยอัตโนมัติ เช่น ต้องรอคิวนานขึ้นหรือใช้งานไม่ได้เลยเป็นต้น.
3) Redundant: หากฐานข้อมูลภายนอกใช้งานไม่ได้เนื่องจากปัจจัยต่างๆ ก็ยังมีระบบนี้ให้ใช้งาน
4) Customizable: แม้ว่าฐานข้อมูลใหญ่ๆ เช่น ncbi หรือ GSAID จะมีจำนวนข้อมูลมหาศาลและมี hardware ประสิทธิภาพสูงไว้ให้บริการ แต่ก็มี policy บางอย่างในการเก็บข้อมูลและการใช้งาน ระบบนี้จะทำให้หน่วยงานสามารถเก็บข้อมูล sequences พร้อมทั้งรูปแบบของ metadata ได้ตรงตามต้องการ 
5) Confidential: หากมีข้อมูลที่เป็นความลับก็สามารถจัดเก็บและเรียกใช้งานได้ภายในหน่วยงานเอง ไม่จำเป็นต้องเปิดเผยข้อมูลแก่บคุคลหรือหน่วยงานภายนอก ยกตัวอย่างเช่น หากมี unknown sequence ที่คิดว่าเป็นเชื้อชนิดใหม่แน่ๆ แล้วต้องการหาว่ามีความใกล้เคียงกับเชื้อสายพันธุ์ใดมากที่สุด แต่ยังไม่ต้องการให้ใครรู้เลย ก็สามารถใช้ระบบนี้เพื่อเปรียบเทียบ sequence กับ database ภายในได้เลย การที่ไม่ต้องส่ง sequence ไปประมวลผลยังภายนอกเป็นการลดหรือตัดโอกาสที่ข้อมูลจะรั่วไหลได้มาก(แม้จะไม่ถึง 100% ก็ตาม)

1 เตรียมข้อมูล
 โคลน git จะได้ root directory (wD) ทีมีไฟล์สคริปต์ต่างๆและ Dockerfile สำหรับ build image
 
 ใน wD/Script เป็นที่เก็บ bash script และ python script สำหรับใช้กับ docker image นี้
 wD/BLASTDB เป็นที่เก็บไฟล์ sequences database
 wD/shapefiles เป็นที่เก็บไฟล์สำหรับวาดแผนที่ ได้จาก ne_110m_admin_0_countries.zip ซึ่งต้องดาวน์โหลดจากเวปไซท์ต้นทาง (ไม่ได้ใส่ไว้ใน github)
 worldcities.csv เป็นไฟล์ข้อมูล lat/lon ของแต่ะประเทศที่ใช้เพื่อ plot occurrences ลงบน world map ซึ่งต้องดาวน์โหลดจากเวปไซท์ต้นทาง (ไม่ได้ใส่ไว้ใน github)
 Metadata.xml เป็นไฟล์ metadata ของ Ratavirus sequences ใน ncbi ที่ดาวน์โหลดมาได้เบื้องต้น (เมื่อเวลาผ่านไป ขนาดจะใหญ่ขึ้นเรื่องๆ ตามจำนวน Rotavirus sequences ใน ncbi; ไม่ได้ใส่ไว้ใน github) 

ในขั้นแรก หลังจาก clone git มาไว้บนเครื่องแล้ว ให้เข้าไปที่ directory wD
จากนั้นทำตามขั้นตอนต่างๆ ดังนี้
1. สร้าง docker image โดยใช้ Dockerfile ด้วยคำสั่ง
`"sudo docker build -t bmrserver:latest ."`

2) ทดสอบว่า image ใช้งานได้หรือไม่
`"sudo docker run --rm -it -v $(pwd):/wD bmrserver blastn -h"`
จะมี help ของ blastn แสดงขึ้นมาที่หน้าจอ
 
3) สร้าง blast sequences database 
	3.1) นำ sequence file ในรูปแบบ fasta (RotaVDB) ใส่ไว้ใน wD/BLASTDB
	3.2) สร้าง BLAST database ด้วยคำสั่ง
`"sudo docker run --rm -it -v $(pwd):/wD bmrserver bash -c' cd /wD/BLASTDB;maskeblastdb -dbtype nucl -parse_seqids -in RotaVDB ' "`
	3.3) ทดสอบ BLAST database ด้วยคำสั่ง
`"sudo docker run --rm -it -v $(pwd):/wD bmrserver blastdbcmd -db BLASTDB/RotaVDB -entry AF309419.1" `
	หาก Database ใช้งานได้ จะปรากฎ sequence ของ "AF309419.1 Human rotavirus KGJ2000" บนหน้าจอ

4) รัน server สำหรับใช้สร้าง world map plot ด้วยคำสั่ง 
`sudo docker run --rm -it -v $(pwd):/wD -p 8080:8080 bmrserver python3 /wD/serverE2.py > /dev/null 2> /dev/null`






 
 