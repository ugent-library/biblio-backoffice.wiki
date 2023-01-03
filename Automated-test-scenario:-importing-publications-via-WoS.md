# Automated test scenario: importing publications via WoS


## 1. Log in on backoffice.biblio.ugent.be with my UGent account through KeyCloak

<img width="1440" alt="Scherm­afbeelding 2023-01-03 om 15 14 00" src="https://user-images.githubusercontent.com/1572885/210375315-b8798606-6d45-468e-abb0-ae562c83e066.png">

<img width="538" alt="Scherm­afbeelding 2023-01-03 om 15 14 10" src="https://user-images.githubusercontent.com/1572885/210375382-ffaab008-2dad-4faf-a9df-073b04afe7d7.png">


## 2. Navigate to publications via left hand navigation bar

<img width="1440" alt="Scherm­afbeelding 2023-01-03 om 15 14 45" src="https://user-images.githubusercontent.com/1572885/210375447-e69fe1b1-9b08-4aaf-b66f-478ab537afd3.png">


## 3. Click top right on "Add Publication"

<img width="1327" alt="Scherm­afbeelding 2023-01-03 om 15 14 48" src="https://user-images.githubusercontent.com/1572885/210375481-accddba4-c1d4-4a79-a49c-a240d6356afa.png">


## 4. Select "Import from Web of Science" from radio button list

<img width="1313" alt="Scherm­afbeelding 2023-01-03 om 15 14 52" src="https://user-images.githubusercontent.com/1572885/210375544-f485adec-461e-4aa3-92c8-59e18cde0136.png">


## 5. Click "Add publication(s)" on top right

<img width="1313" alt="Scherm­afbeelding 2023-01-03 om 15 14 52" src="https://user-images.githubusercontent.com/1572885/210375544-f485adec-461e-4aa3-92c8-59e18cde0136.png">


## 5. See screen to upload files, via interface (clicking) or dropzone (drop file)

<img width="1327" alt="Scherm­afbeelding 2023-01-03 om 15 15 00" src="https://user-images.githubusercontent.com/1572885/210375881-fd535ce5-0cd3-46a4-9afa-f0765747ad5d.png">


## 6. Use interface or dropzone to upload a WoS file with multiple publications (exported full text, full records, from WoS according to the [guidelines](https://onderzoektips.ugent.be/en/tips/00002067/))

File example:

[savedrecs-multiple-wos.txt](https://github.com/ugent-library/biblio-backoffice/files/10337405/savedrecs-multiple-wos.txt)

<img width="810" alt="Scherm­afbeelding 2023-01-03 om 15 15 12" src="https://user-images.githubusercontent.com/1572885/210375907-9ed55f2d-41b1-4ebc-869e-d5a744485c1d.png">

### 6.1. Uploading feedback

<img width="1440" alt="Scherm­afbeelding 2023-01-03 om 15 15 20 (2)" src="https://user-images.githubusercontent.com/1572885/210376020-91aac96f-5f3f-433b-a07a-809e39d4bf5a.png">


## Editing possibilities

### 7.a [Success scenario] See an overview of all records that were imported

![Scherm­afbeelding 2023-01-03 om 15 27 36](https://user-images.githubusercontent.com/1572885/210376789-bdfd2ade-68b9-4a6f-97a5-3be8de325ee7.png)


### 7.a.1. Get possibility to view publication (different scenario)

![Scherm­afbeelding 2023-01-03 om 15 26 45](https://user-images.githubusercontent.com/1572885/210376667-6dc09922-de1b-413c-b546-b2950e9062d6.png)


### 7.a.2. Get possibility to remove publication (different scenario)

![Scherm­afbeelding 2023-01-03 om 15 26 45](https://user-images.githubusercontent.com/1572885/210376667-6dc09922-de1b-413c-b546-b2950e9062d6.png)


### 8. Imported editing possibilities

### 8.a.3. Get possibility to edit Description, People & Affiliations, Full text & Files (different scenario)

![Scherm­afbeelding 2023-01-03 om 15 30 02](https://user-images.githubusercontent.com/1572885/210377255-3b0e9e83-cfb2-439a-afc8-e6923462c220.png)


### 8.b [? Failed scenario – **does not exist yet**] Get message of failed records (and which ones specifically)
### 8.b [? Doubles scenario – **does not exist yet**] Get message of double records (and which ones specifically)
Opt out whenever possible

## 8. Saving and publishing possibilities

### 8.a. Get possibility to save all records as a draft and get redirected to search overview
![Scherm­afbeelding 2023-01-03 om 15 28 24](https://user-images.githubusercontent.com/1572885/210376937-2167e930-ba78-4135-a974-ba3a2dcec127.png)

### 8.b. Get possibility to publish all records
Go to step 9

## 9. Validate records before publishing, and give people the possibility to go back to edit the records to let them validate or save them as drafts
![Scherm­afbeelding 2023-01-03 om 15 30 42](https://user-images.githubusercontent.com/1572885/210377370-1ea9373d-1990-44d5-b74f-1aa03433a3c3.png)
