# Examination slutuppgift

**Samuel Lissbro**

## Syfte

Syftet med denna dokumentation är att redovisa mina kunskaper och det praktiska arbete jag har genomfört under examinationen i AWS. Jag kommer att visa hur jag har byggt upp och konfigurerat en säker, skalbar och tillgänglig WordPress-miljö för Nordvik Fastigheter AB. 
Jag redovisar mina val, konfigurationer, övervakning och kostnadsberäkning samt hur lösningen kan utvecklas mot cloud native.



## CloudFormation nordvik-network

CloudFormation-stacken nordvik-network skapar Nordviks nätverk i AWS. Den bygger ett VPC med publika och privata subnät i två availability zones i eu-north-1. Det ger en grund för webbservrar, databaser och lastbalanserare.

| Resurs | Namn | Funktion |
|---|---|---|
| VPC | nordvik-vpc | Nordviks isolerade nätverk |
| Publikt subnät A | nordvik-public-a | Publik trafik i AZ 1a |
| Publikt subnät B | nordvik-public-b | Publik trafik i AZ 1b |
| Privat subnät A | nordvik-private-a | Interna resurser i AZ 1a |
| Privat subnät B | nordvik-private-b | Interna resurser i AZ 1b |
| Internet Gateway | nordvik-igw | Internetanslutning för publika subnät |
| Publik Route Table | nordvik-public-rt | Styr trafik till Internet Gateway |
| Privat Route Table | nordvik-private-rt | Intern trafik utan direkt internetväg |
| Security Group | nordvik-alb-sg | Tillåter HTTP och HTTPS till lastbalanseraren |
| Security Group | nordvik-web-sg | Skyddar webbservrarna |
| Network ACL | nordvik-public-nacl | Extra trafikfiltrering för publika subnät |
| S3 Gateway Endpoint | nordvik-s3-endpoint | Ger privata resurser åtkomst till S3 utan NAT Gateway |

---

## VPC och subnät

Stacken skapar ett VPC med fyra subnät: två publika och två privata. De är fördelade över två Availability Zones (eu-north-1a och eu-north-1b).

### Subnät

- nordvik-public-a – 10.0.1.0/24
- nordvik-public-b – 10.0.3.0/24
- nordvik-private-a – 10.0.2.0/24
- nordvik-private-b – 10.0.4.0/24

### Routetabeller

- nordvik-public-rt – används av de publika subnäten för trafik till internet.
- nordvik-private-rt – används av de privata subnäten, som saknar direkt internetanslutning.

### Network ACL

- nordvik-public-nacl – styr vilken trafik som tillåts till och från de publika subnäten.
- De privata subnäten använder VPC:ts standard-ACL.

Jag har lagt nätverket i två Availability Zones för att minska risken att allt slutar fungera om en zon får problem. Jag har också delat upp nätverket i publika och privata subnät för att hålla resurserna åtskilda.

### Verifiering


<img width="2458" height="212" alt="VPCsubnet" src="https://github.com/user-attachments/assets/932243d3-50a4-41d7-95a6-6b200687e78a" />
<img width="1608" height="240" alt="vpc2" src="https://github.com/user-attachments/assets/3f9d9c23-62a1-463f-b915-eb18e5527a90" />


## Internet Gateway

Stacken skapar nordvik-igw som kopplar det publika nätverket till nätet, det gör att resurser i de publika subnäten kan kommunicera med internet.

## Security Groups

Stacken skapar två Security Groups:

- nordvik-alb-sg – tillåter trafik på port 80 och 443 till lastbalanseraren.
- nordvik-web-sg – tillåter webbtrafik från lastbalanseraren och SSH från en godkänd IP-adress.

## S3 Gateway Endpoint

Stacken skapar en koppling till S3 via den privata routetabellen. Det gör att resurser i det privata nätverket kan nå S3 utan att gå via internet.

### Verifiering

<img width="2484" height="142" alt="gateway1" src="https://github.com/user-attachments/assets/e2fec80a-9012-4927-bd5a-f42f2ab0f74b" />
<img width="2656" height="214" alt="sg-groups" src="https://github.com/user-attachments/assets/0fd6e854-8e67-4fab-9254-d4a4d355bf6a" />


Security Groups styr trafiken till resurserna. Lastbalanseraren tillåter HTTP och HTTPS från alla IP-adresser, medan webbservern bara tillåter HTTP och SSH från min IP-adress.
Under arbetet tillåts SSH från min egen IP-adress. Vid driftsättning ändras regeln i nordvik-web-sg till Nordviks kontorsnät 198.51.100.0/24 och min tillfälliga IP-regel tas bort.

<img width="2608" height="166" alt="regler-web-sg" src="https://github.com/user-attachments/assets/39616801-4fc9-4406-81d7-30f21929561d" />

<img width="2516" height="154" alt="regler-lastbalanserare" src="https://github.com/user-attachments/assets/dd7df3ba-cbd3-466f-b22a-8a28226f8920" />


### Verifiering

nordvik-s3-endpoint gör att resurser i det privata nätverket kan nå S3 utan att gå via internet.

<img width="2440" height="108" alt="s3-endpoint" src="https://github.com/user-attachments/assets/80a33de4-910d-4321-93a8-b1d15dc9a317" />


---

## CloudFormation  nordvik-data

CloudFormation-stacken nordvik-data skapar lagring för Nordviks filer och säkerhetskopior. Den innehåller ett EFS-filsystem och en S3-bucket för backup.

| Resurs | Namn | Funktion |
|---|---|---|
| S3 Bucket | nordvik-backup-22 | Lagrar säkerhetskopior |
| S3 Bucket Policy | nordvik-backup-22 | Kräver säker anslutning via HTTPS |
| EFS | nordvik-efs | Delad fillagring |
| EFS Mount Target A | – | Ansluter EFS till privat subnät A |
| EFS Mount Target B | – | Ansluter EFS till privat subnät B |
| Security Group | nordvik-efs-sg | Styr åtkomsten till EFS |

### EFS

Jag har skapat ett krypterat filsystem som heter nordvik-efs. Där kan webbservrarna spara och dela filer.
Jag har också skapat två Mount Targets, ett i varje privat subnät, så att EFS kan användas i båda tillgänglighetszonerna.
Med EFS uppfylls kravet på delad fillagring. Filerna sparas separat från webbservrarna och finns därför kvar även om en server byts ut.

### Verifiering

<img width="2602" height="176" alt="image" src="https://github.com/user-attachments/assets/511690c3-917f-42f1-a46b-0c0562403696" />

<img width="2240" height="238" alt="image" src="https://github.com/user-attachments/assets/6f9b1917-357f-48f5-abec-e045e6619fef" />

## Security Group för EFS

CloudFormation skapar Security Group `nordvik-efs-sg`. Den tillåter trafik på port 2049 (NFS) från webbservrarnas Security Group `nordvik-web-sg`.
Det gör att webbservrarna kan ansluta till EFS och dela filer, samtidigt som åtkomsten begränsas till webbservrarna.

## Verifiering

<img width="2518" height="242" alt="image" src="https://github.com/user-attachments/assets/27dd21b6-d8ce-4078-8995-b90b51b27307" />

## S3 Bucket

CloudFormation skapar bucketen `nordvik-backup-22` i regionen (`eu-north-1`). Den ska användas för säkerhetskopior.

<img width="1626" height="104" alt="image" src="https://github.com/user-attachments/assets/3ccc1bd9-8f65-43b9-b865-14b075173ac7" />

Block all public access är aktiverat. Det innebär att bucketen och dess filer inte kan nås publikt.

<img width="754" height="114" alt="image" src="https://github.com/user-attachments/assets/25cb092d-0a33-4f58-b83b-fd8175d9469a" />

### S3-kryptering

Jag har aktiverat SSE-S3 så att nya filer i `nordvik-backup-22` krypteras automatiskt. Det hjälper till att skydda Nordviks säkerhetskopior.

Verifiering: Krypteringen syns i AWS-portalen och är även inställd i CloudFormation-mallen `data.yaml`.

### S3 – Livscykelregel för 30 dagars lagring

CloudFormation skapar en livscykelregel som automatiskt tar bort säkerhetskopior efter 30 dagar. Jag har verifierat att regeln är aktiverad i AWS-portalen.

<img width="2256" height="250" alt="image" src="https://github.com/user-attachments/assets/7892a1a0-b3a0-4ebd-92d0-1f0b32fd9621" />

---

# CloudFormation – webb

CloudFormation-stacken `webb` skapar Nordviks webbserver och tillhörande IAM-behörigheter. Den innehåller en EC2-instans för WordPress, IAM-grupper för administratörer och konsulten samt behörigheter för övervakning och säkerhetskopiering.

## Resurser som stacken skapar

| Resurs | Namn | Funktion |
|---|---|---|
| EC2 | nordvik-web | Webbserver |
| IAM Group | nordvik-admin | Administratörsbehörighet för Nordvik IT |
| IAM Group | nordvik-konsult | Läsbehörighet för extern konsult |
| IAM Role | nordvik-ec2-role | Behörigheter för EC2 |
| Instance Profile | nordvik-ec2-profile | Kopplar rollen till EC2 |
| Managed Policy | nordvik-cloudwatch-agent | Behörigheter för CloudWatch Agent |
| Managed Policy | nordvik-s3-backup-access | Läs- och skrivbehörighet till S3-backup |

## EC2 – webbserver

Stacken skapar en EC2-instans med namnet nordvik-web. Instansen använder typen t3.micro, har en krypterad 10 GB gp3-disk och placeras i det subnät som anges vid driftsättningen. Det är på denna instans som Nordviks webbplats kommer att köras.

### Verifiering

<img width="2042" height="76" alt="image" src="https://github.com/user-attachments/assets/e11fbbfe-9422-4416-8bbe-465f5443d9f9" />


## IAM – Användargrupper

Stacken skapar två IAM-grupper:

* `nordvik-admin` får administratörsbehörighet via AWS AdministratorAccess.
* `nordvik-konsult` får läsbehörighet för infrastrukturen och övervakningen.

Själva IAM-användarna skapas manuellt och läggs till i respektive grupp.

Syfte: Att använda gruppbaserad behörighetshantering enligt RBAC. Det gör det enklare att administrera behörigheter och att lägga till eller ta bort användare utan att behöva ändra behörigheter för varje person separat.

### Verifiering av administratörsbehörighet

AdministratorAccess är kopplad till administratörsgruppen nordvik-admin.

<img width="1774" height="170" alt="Skärmbild 2026-12-05 083502" src="https://github.com/user-attachments/assets/96435dba-d7e7-4a40-a43a-18dd6c9bd163" />

Policyn `nordvik-consultant-readonly` är tillagd i konsultgruppen.

<img width="1404" height="142" alt="Skärmbild 2026-12-05 084728" src="https://github.com/user-attachments/assets/8e5f04c2-3354-4158-8aac-d6c7c6a92f27" />


### Verifiering

MFA: Alla fem IAM-användare har MFA aktiverat för säkrare inloggning.


<img width="2248" height="436" alt="image" src="https://github.com/user-attachments/assets/91b02d69-975c-4fa1-9dd3-f0e84171c50f" />


<img width="2276" height="150" alt="image" src="https://github.com/user-attachments/assets/e59d40d1-b6f6-4907-8c2c-e2ab336de13b" />



## IAM – roll och behörigheter för EC2

Stacken skapar rollen `nordvik-ec2-role` och Instance Profile `nordvik-ec2-profile`, som kopplar rollen till webbservern.

Rollen får två huvudsakliga behörigheter:

* `nordvik-cloudwatch-agent` ger behörighet att skicka övervakningsdata och loggar till CloudWatch samt läsa konfiguration från Parameter Store.
* `nordvik-s3-backup-access` ger webbservern rätt att läsa och skriva säkerhetskopior i S3, men inte radera dem.

Syfte: Webbservern får nödvändiga behörigheter utan att åtkomstnycklar behöver sparas på servern.

## Säkerhet för EC2

Mallen använder IMDSv2 och skapar en krypterad 10 GB-disk till EC2.

---

## IAM-roll och behörigheter för EC2

Stacken skapar rollen `nordvik-ec2-role` och Instance Profile `nordvik-ec2-profile`, som kopplar rollen till webbservern. 
Syftet är att ge webbservern rätt behörigheter utan att behöva spara åtkomstnycklar på servern.

Rollen har två policys:

* `nordvik-cloudwatch-agent` gör att webbservern kan skicka mätvärden och loggar till CloudWatch.
* `nordvik-s3-backup-access` gör att webbservern kan läsa och spara säkerhetskopior i S3, men inte ta bort dem.

### Verifiering 

<img width="500" height="100" alt="image" src="https://github.com/user-attachments/assets/327d007c-5dfb-4511-b947-6ad3d4e607f6" />

<img width="350" height="200" alt="Skärmbild 2026-12-04 185238" src="https://github.com/user-attachments/assets/0a2e4892-5e33-47fc-8fbf-6aec3c9d1f21" />

---

## Amazon RDS – Databas

Jag har valt Amazon RDS med MariaDB för att lagra WordPress webbplatsdata. Databasen hanteras av AWS och är separat från webbservern.

### Databaskonfiguration

| Inställning | Värde |
|---|---|
| AWS-tjänst | Amazon RDS |
| Databasidentifierare | nordvik-db |
| Databasmotor | MariaDB |
| Databasnamn | wordpress |
| Användare | admin |
| Region | eu-north-1 (Stockholm) |
| Port | 3306 |

Databasen är privat och kan inte nås direkt från internet. Säkerhetsgruppen `nordvik-db-sg` tillåter endast anslutningar på port 3306 från webbserverns säkerhetsgrupp `nordvik-web-sg`.

### Verifiering

<img width="2192" height="106" alt="image" src="https://github.com/user-attachments/assets/ba6e07f3-a432-4bb9-bf9f-6f4690fa4602" />


### Säkerhetsgrupp för databasen

Säkerhetsgruppen `nordvik-db-sg` tillåter webbservrarna att ansluta till databasen via port 3306. Publicly accessible är inställt på No, vilket innebär att databasen inte kan nås direkt från internet. Detta skyddar databasen och begränsar åtkomsten till webbservrarna.

### Verifiering 

<img width="862" height="304" alt="databas 1" src="https://github.com/user-attachments/assets/6e1b4ba3-5814-4b6d-ac20-1dbf7df37ef0" />

<img width="2596" height="226" alt="Databas02" src="https://github.com/user-attachments/assets/eb0a8a00-408c-4332-a39d-f388e13ef900" />

## EFS – Delad fillagring

Jag har skapat ett krypterat EFS-filsystem som heter `nordvik-efs`. Det har monteringsmål i två Availability Zones, `eu-north-1a` och `eu-north-1b`. 
EFS är kopplat till webbservern på `/var/www/html/wp-content`, där WordPress sparar sina uppladdade filer. Det gör att webbservrarna kan dela filer och att filerna finns kvar även om en server går bort.

### Verifiering 

<img width="2606" height="156" alt="Efs1" src="https://github.com/user-attachments/assets/fd87f3d7-1b29-4404-b071-802eea76172b" />

<img width="2458" height="256" alt="efs2" src="https://github.com/user-attachments/assets/3d186ca3-c5bc-4b17-be9d-38c7747a4496" />

<img width="1078" height="132" alt="efsmontering" src="https://github.com/user-attachments/assets/6ef3606d-05ba-4823-8ecf-c7748ddd28cf" />

---

## Launch Template – nordvik-web-lt

Jag har skapat en Launch Template som heter `nordvik-web-lt`. Den används som mall när Auto Scaling startar nya webbservrar automatiskt.

Mallen använder:

* min egen AMI `nordvik-web-ami`
* instanstypen `t3.micro`
* nyckelparet `nova-key`
* säkerhetsgruppen `nordvik-web-sg`
* IAM-profilen `nordvik-ec2-profile`

Jag har också aktiverat inställningen för EC2 Auto Scaling. Subnät väljs senare, när jag skapar Auto Scaling Group.

### Resultat

<img width="2600" height="114" alt="image" src="https://github.com/user-attachments/assets/349c7ca6-be4d-4289-b17d-c1aa3dd1433f" />

<img width="2266" height="100" alt="image" src="https://github.com/user-attachments/assets/c00f3164-3aab-4c57-b907-c1cd3814360b" />

## Target Group – nordvik-web-tg

Jag har skapat en Target Group med namnet `nordvik-web-tg` för Nordviks webbservrar.

Följande inställningar används:

| Inställning | Värde |
|---|---|
| Target type | Instances |
| Protocol | HTTP |
| Port | 80 |
| Health check path | /wp-login.php |
| VPC | Nordviks VPC |

Jag har registrerat den befintliga EC2-instansen `nordvik-web` som target på port 80. Target Group använder hälsokontroller för att kontrollera att webbservern kan ta emot trafik.

### Resultat

<img width="2242" height="270" alt="image" src="https://github.com/user-attachments/assets/a2bfbacf-da13-4989-ad42-ba8872795a66" />

## Target Group – nordvik-web-tg

Jag har skapat en target group som heter `nordvik-web-tg`. Den håller reda på vilka webbservrar som ska ta emot trafik och kontrollerar att de fungerar. Lastbalanseraren använder den för att skicka trafiken till rätt webbserver.

## Application Load Balancer – nordvik-alb

Jag har skapat en lastbalanserare som heter `nordvik-alb`. Den tar emot trafik från internet och skickar den vidare till webbservern via `nordvik-web-tg`.

Den använder två publika subnät i olika Availability Zones. Det gör lösningen mer tillgänglig om något skulle sluta fungera.

## Resultat

Lastbalanseraren är skapad och har status Active.

<img width="2696" height="296" alt="Skärmbild 2026-12-04 223702" src="https://github.com/user-attachments/assets/ed082470-7f1c-4589-859d-9a8ab9978560" />

All trafik skickas till nordvik-web-tg via HTTP port 80.

<img width="1860" height="228" alt="Skärmbild 2026-12-04 224113" src="https://github.com/user-attachments/assets/55f10d13-1825-4ed0-aaea-619dcbe5e948" />

## Verifiering – WordPress via ALB

Jag har öppnat Nordviks WordPress-sida via lastbalanserarens DNS-adress. Det visar att portalen är åtkomlig från internet via `nordvik-alb`.

<img width="1738" height="848" alt="image" src="https://github.com/user-attachments/assets/6fe9cce0-a156-4cc9-8ea4-852ca63371b0" />


---

## Test – Automatisk skalning vid hög belastning

Jag genomförde ett belastningstest genom att SSH-ansluta till de två webbservrarna och belasta deras processorer.

När CPU-belastningen passerade skalningsmålet på 50 % reagerade Auto Scaling automatiskt. Antalet önskade instanser ökade först från två till tre och därefter från tre till fyra.

## Resultat 

Testet visar att Auto Scaling kan starta fler webbservrar när belastningen ökar.

<img width="1762" height="292" alt="image" src="https://github.com/user-attachments/assets/2c2be157-4b6e-496b-90bc-ca8ded5384b1" />

## Kontroll av Target Group 

Jag kontrollerade Target Group `nordvik-web-tg` i AWS. Alla tre registrerade webbservrar hade status Healthy. Två servrar ligger i `eu-north-1a` och en i `eu-north-1b`.

Det visar att ALB har friska webbservrar att skicka trafik till i båda Availability Zones.

<img width="2658" height="218" alt="image" src="https://github.com/user-attachments/assets/7561a277-5302-4345-910a-10fcc45548ef" />


## Kontroll av Auto Scaling Group

Jag kontrollerade att Auto Scaling Group hade två servrar igång. Båda var Healthy och låg i varsin Availability Zone. Det visar att servrarna fungerar som de ska och att det finns en server i varje zon.

<img width="2606" height="362" alt="Skärmbild 2026-12-05 051010" src="https://github.com/user-attachments/assets/2b8bec5e-fd6b-4fa0-9c5d-42d013bf9945" />

## Test av EC2:s åtkomst till S3

Jag kontrollerade att webbservern kunde komma åt S3 med hjälp av IAM-rollen `nordvik-ec2-role`.

Först testade jag att lista innehållet i bucketen. Därefter skapade jag en liten testfil och laddade upp den till `nordvik-backup-22/backup/`.

Jag kontrollerade sedan i AWS att filen fanns i S3.

Testet fungerade. Webbservern kan alltså läsa och ladda upp filer till S3 utan att några åtkomstnycklar behöver sparas på servern.

### Resultat 

<img width="1238" height="166" alt="image" src="https://github.com/user-attachments/assets/d51f8bc0-8cac-45f7-bd82-dad2cd363716" />

<img width="2410" height="180" alt="image" src="https://github.com/user-attachments/assets/5a8b972c-9e71-40f3-b336-2d7bdb20ad43" />


## Databasbackup från RDS till S3

Jag anslöt till MariaDB från EC2-servern och kontrollerade att WordPress-databasen innehöll sina tabeller.

Sedan skapade jag en backup av databasen med mysqldump och laddade upp den till S3-bucketen nordvik-backup-22, i mappen backup/.

Jag kontrollerade med AWS CLI att backupfilen fanns i S3.

Backupen sparas separat från webbservern. S3-bucketen är inställd på att ta bort filer efter 30 dagar.

### Kontroll av backupen 

<img width="1818" height="212" alt="Skärmbild 2026-12-05 053918" src="https://github.com/user-attachments/assets/4dfd347c-66f2-4626-8930-dda47e041bba" />

<img width="1928" height="368" alt="Skärmbild 2026-12-05 054706" src="https://github.com/user-attachments/assets/ab79ec07-7c8c-4e8c-9f38-3a2ce5c6d94c" />

### Test av backupskript

Jag skapade ett skript som kopierar WordPress-databasen och bilderna från EFS till S3.

Jag körde skriptet och kontrollerade att filerna hade laddats upp.

Kontrollen visade att både databasbackupen och de fem bilderna fanns i S3.

Filerna sparas i S3 och tas bort efter 30 dagar.

Detta uppfyller Nordviks krav på att databas och filer ska säkerhetskopieras till S3 och sparas i 30 dagar, separat från webbservrarna.

<img width="1830" height="496" alt="image" src="https://github.com/user-attachments/assets/bf3f4490-d32a-44b1-9a8a-73d7a890fbae" />


---

### Test av konsultens läsbehörighet

Jag loggade in med konsultkontot mikael.lindberg och kontrollerade att användaren kunde se EC2-instanserna.

Jag försökte även stoppa en instans. AWS nekade åtgärden eftersom kontot saknar behörigheten ec2:StopInstances.

Testet visar att konsulten kan läsa information om instanserna men inte stoppa dem.

### Verifiering

<img width="2108" height="204" alt="Skärmbild 2026-12-05 080442" src="https://github.com/user-attachments/assets/dcc27858-8179-4a0c-bbfa-0c37540e29e2" />
<img width="2752" height="524" alt="Skärmbild 2026-12-05 080214" src="https://github.com/user-attachments/assets/7c7c12f4-2381-4468-812a-0f9ecd25a244" />

### Test av läsbehörighet i S3

Jag testade att EC2 kunde ladda ner `test-backup.txt` från S3. Jag kontrollerade även filens innehåll med `cat`. Filen kunde läsas utan problem.

<img width="1716" height="186" alt="Skärmbild 2026-12-05 081101" src="https://github.com/user-attachments/assets/08d7a015-710a-4f0f-b2b3-1344027b9489" />

### Test av raderingsbehörighet i S3

Jag försökte radera `test-backup.txt` från S3 med EC2-servern. AWS nekade försöket med `AccessDenied` eftersom IAM-rollen saknar behörigheten `s3:DeleteObject`. 
Testet visar att EC2 inte kan radera filer i bucketens backupmapp.

<img width="1824" height="242" alt="Skärmbild 2026-12-05 081126" src="https://github.com/user-attachments/assets/2b1afb9c-57ba-431b-9bec-dfbb76859638" />

---

## Central övervakning och larm

Jag har skapat en CloudWatch-konfiguration i Parameter Store som heter `AmazonCloudWatch-nordvik`. Den används för att samla in information om minne, disk och webbserverns loggar.

Jag har också skapat två logggrupper för webbserverns access- och felloggar.

Sedan uppdaterade jag Launch Template till version 2 och lade till installationen av CloudWatch Agent. Den nya versionen används nu som standard.

### Resultat 

<img width="2460" height="148" alt="image" src="https://github.com/user-attachments/assets/304b7c7d-1d83-4d05-8ec5-17f5e0169490" />

<img width="2298" height="108" alt="image" src="https://github.com/user-attachments/assets/ed8f9f8e-998e-4a55-aacb-431f50047a03" />


För att hålla koll på Nordviks webbservrar har jag skapat tre larm i Amazon CloudWatch. De övervakar CPU, minne och diskutrymme för att upptäcka om belastningen blir för hög.

Larmen är inställda på följande gränsvärden:

* CPU: Över 70 % användning.
* Minne: Över 80 % användning.
* Disk: Över 80 % användning.

Jag har döpt larmen till `Nordvik-cpu-high`, `nordvik-minne` och `nordvik-disk`. När jag kontrollerade dem visade alla statusen OK.

Jag har också skapat ett SNS-topic som heter `nordvik-larm`. Det ska användas för att skicka e-postmeddelanden när larmen utlöses.


### Verifiering

<img width="2516" height="208" alt="Skärmbild 2026-12-06 060125" src="https://github.com/user-attachments/assets/4a9ec5be-67b2-468d-88e6-6f2d5c4c796a" />

<img width="2334" height="236" alt="Skärmbild 2026-12-06 060152" src="https://github.com/user-attachments/assets/dfb3ee12-3858-49d3-97bf-041d8c75b2c7" />

### Verifiering av CPU-larm: 
E-postavisering från CloudWatch när larmet Nordvik-cpu-high aktiverades.

<img width="1218" height="152" alt="Skärmbild 2026-12-06 091058" src="https://github.com/user-attachments/assets/5d2ce8d8-8bfc-4769-8fba-273ce759f17e" />


### Dashboard

Jag har även skapat en dashboard i CloudWatch för att samla övervakningen på ett ställe och få en bättre överblick över driften.

<img width="1596" height="648" alt="image" src="https://github.com/user-attachments/assets/97a51bec-b292-4b7c-bc80-4e115f7ac11a" />

## Verifiering av konsultbehörighet

Jag loggade in som extern konsult och kontrollerade CloudWatch. Konsulten kan se larmen och deras status, men saknar behörighet att ändra dem. Det visar att läsbehörigheten fungerar som tänkt.

<img width="2664" height="484" alt="image" src="https://github.com/user-attachments/assets/34aea792-332b-403c-b770-d383905e293f" />



---


### Kostnadsberäkning – EC2

Nordviks webbservrar beräknas med två `t3.micro` som grund, fördelade över två Availability Zones. 
Vid månadsskiftet, då trafiken kan öka till 120 samtidiga besökare, räknar kalkylen med upp till fyra servrar. 

Eftersom perioden med högre belastning sker mellan den 25:e och den 2:a har den uppskattats till åtta dagar per månad. Jag använder On-Demand-priser i beräkningen och varje instans har en krypterad 10 GB gp3-disk, vilket också ingår i kostnadsberäkningen.

### Kostnadsberäkning – RDS

Jag tog med MariaDB med `db.t3.micro`, Single-AZ, On-Demand och 24 timmar per dygn i min beräkning. Lagringen sattes till 20 GB gp2. Database Insights Standard inkluderades, medan RDS Proxy valdes bort.

### Kostnadsberäkning – EFS

I kalkylen lade jag även till EFS med Standard Storage och 20 GB lagring. 

### Kostnadsberäkning – VPC

I VPC-kalkylatorn angav jag 3 publika IP-adresser som används av EC2-instanserna.

### Application Load Balancer

För lastbalanseraren angav jag 0,25 GB per timme i datatrafik till EC2-servrarna. 
Det är en uppskattning som bygger på Nordviks krav på cirka 2 600 besök per dag och att varje besök använder drygt 2 MB data.

### Kostnadsberäkning – S3

Beräkningen för S3 uppskattade jag lagringsbehovet till 22 GB per månad i S3 Standard. Uppskattningen baseras på cirka 20 GB uppladdade filer och 2 GB databas som säkerhetskopieras. Säkerhetskopiorna lagras i S3 och sparas i 30 dagar.

## Amazon CloudWatch

Jag lade till Amazon CloudWatch i AWS Pricing Calculator för att uppskatta kostnaden för Nordviks övervakning.

Jag valde regionen Europe (Stockholm) och angav följande:

* Metrics: 6 stycken från CloudWatch Agent.
* Dashboards: 1 styck.
* Standardlarm: 3 stycken, för CPU, minne och disk.

### Resultat: 

Den uppskattade månadskostnaden är 108,34 USD. Det ligger 11,66 USD under Nordviks budget på 120 USD per månad.


<img width="1978" height="794" alt="Skärmbild 2026-12-06 084831" src="https://github.com/user-attachments/assets/f62541f5-3586-44c9-a5c8-d026b9647abb" />


### AWS Budget – budget med larm

Jag skapade en månadsbudget på 120 USD för vik. AWS skickar larm när kostnaden når 85 % och 100 % av budgeten.

<img width="2224" height="184" alt="Skärmbild 2026-12-06 093840" src="https://github.com/user-attachments/assets/0cac2255-aa4d-40d2-8895-fa34c8bf6790" />


---

## Varför monitorering är viktig för vik

vik behöver kunna se hur webbservrarna mår och upptäcka problem i tid. Portalen har oftast lite trafik, men vid månadsskiftet kan antalet besökare öka kraftigt. Då måste servrarna klara en högre belastning.
Med CloudWatch kan jag följa CPU, minne och diskutrymme, och samla webbserverns loggar på ett ställe. 
Jag har också skapat larm som skickar ett meddelande när ett gränsvärde överskrids. Då kan Nordviks IT-drift agera innan besökarna märker några problem.

## Vad kan hända utan monitorering?

* Hög CPU-belastning kan göra portalen långsam eller otillgänglig.
* För lite ledigt minne kan göra att webbservern fungerar sämre eller slutar svara.
* En full disk kan göra att WordPress inte kan spara filer eller fungera som det ska.
* Utan loggar blir det svårare att hitta orsaken till fel och driftstörningar.
* Om larm saknas kan problemen pågå längre innan IT-driften upptäcker dem.

För Nordvik är monitoreringen därför viktig för att hålla portalen tillgänglig, upptäcka fel i tid och göra det enklare att sköta driften.

---


## Cloud native: Strategi för Nordvik

Cloud native betyder att lösningen byggs för att användas i molnet, i stället för att bara flytta befintliga servrar dit. Tanken är att kunna skala, byta ut och starta om olika delar på ett enkelt sätt.

Det finns tre nivåer:

* VM (EC2): Nordvik ansvarar för servern och OS.
* Container (ECS med Fargate): Applikationen körs i en container och AWS sköter serverkapaciteten.
* Serverless (Lambda): Nordvik skriver koden och AWS sköter servrarna och skalningen.

## Strategi för Nordvik

### Steg 1 – Börja med Lambda

Nordvik kan börja använda Lambda för mindre uppgifter, som till exempel att kontrollera att webbplatsen fungerar. Funktionen kan köras automatiskt med EventBridge, utan att en server behöver vara igång hela tiden.

### Steg 2 – Flytta WordPress till containers

Nästa steg kan vara att köra WordPress i containers med ECS och Fargate. Då behöver Nordvik inte själv hantera servrarna. Containeravbilderna sparas i ECR. 
RDS kan behållas för databasen, EFS för uppladdade filer och ALB för att fördela trafiken.

### Steg 3 – Fler automatiserade funktioner

Nordvik kan använda Lambda till fler uppgifter som startar när något händer. Ett exempel är bildbehandling när en fil laddas upp till S3.

## För- och nackdelar med tjänsterna

### EC2 (VM)

* Fördel: Nordvik har stor kontroll över servern och kan fortsätta använda den befintliga lösningen.
* Nackdel: Nordvik behöver själv sköta operativsystem, uppdateringar och underhåll.

### ECS med Fargate (Container)

* Fördel: Det blir enklare att uppdatera och skala WordPress utan att Nordvik behöver sköta själva servrarna.
* Nackdel: Det krävs arbete med att bygga och hantera containers och avbilder.

### Lambda (Serverless)

* Fördel: AWS sköter servrarna och Nordvik betalar för hur mycket funktionen används.
* Nackdel: Lambda passar för mindre uppgifter och händelser, men inte för att köra hela WordPress-webbplatsen.

## Slutsats

Jag rekommenderar att Nordvik tar stegen mot cloud native i lugn takt. Först kan Lambda användas för mindre automatiska uppgifter. Senare kan WordPress flyttas till containers med ECS och Fargate. RDS, EFS och ALB kan behållas. På så sätt kan Nordvik utveckla sin lösning steg för steg utan att behöva ändra allt på en gång.
