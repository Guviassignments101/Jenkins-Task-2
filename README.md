# Jenkins-Task-2
Create a simple script file and push it to repo. Create a project in Jenkins connected to your GitHub repository. When a commit is made to your repo, automatically build must get triggered from Jenkins and the output must be shared to me via email.

STEP 1 - Launch AWS EC2 Update Server Install Java jenkins docker
<img width="1907" height="735" alt="image" src="https://github.com/user-attachments/assets/6b1480bd-5914-456b-9fff-b167837c4755" />
<img width="1900" height="742" alt="image" src="https://github.com/user-attachments/assets/079f6899-d7cf-4ee8-b6f9-c11f706c2563" />

Step 2 - Allow jenkins to use docker and restart
<img width="1911" height="192" alt="image" src="https://github.com/user-attachments/assets/8a2a2fb4-c020-44cc-84ff-08c7dcfb144d" />

STEP 3 - Open Jenkins and install suggested plugins
<img width="1895" height="955" alt="image" src="https://github.com/user-attachments/assets/d5e8b4f1-9c62-46d0-b427-c796190ad859" />

STEP 4 -  Clone Repository on EC2 
<img width="1912" height="570" alt="image" src="https://github.com/user-attachments/assets/70f67a7c-bdb9-453f-be6b-149a849e5dfe" />

STEP 5 - Create Script and make it executable
<img width="1896" height="57" alt="image" src="https://github.com/user-attachments/assets/d29601c7-b963-4660-ab30-b768ef863255" />
<img width="1912" height="745" alt="image" src="https://github.com/user-attachments/assets/d3736455-5ce8-48e1-a914-bf98cd1b7f2d" />
<img width="1898" height="740" alt="image" src="https://github.com/user-attachments/assets/a26796ae-3fa0-4e35-8fb5-97b8e9376717" />

STEP 6 - Create Dockerfile
<img width="1902" height="742" alt="image" src="https://github.com/user-attachments/assets/27daffb7-8266-4848-a001-0681267d0958" />

STEP 7 - Create Jenkinsfile
<img width="1901" height="747" alt="image" src="https://github.com/user-attachments/assets/ed716ad7-9275-4c6d-a4d2-b6d3acb57169" />
pipeline {

STEP 8 - Push Code

<img width="1900" height="508" alt="image" src="https://github.com/user-attachments/assets/46545c80-2ab3-4531-916b-9aa059972aaa" />
<img width="952" height="336" alt="image" src="https://github.com/user-attachments/assets/721d5245-d190-417f-b5ee-6044bb47ef10" />

STEP 9 - Configure SMTP port 587
<img width="1900" height="932" alt="image" src="https://github.com/user-attachments/assets/7ffe2322-fadf-4866-aebd-910efbfec0bd" />
<img width="1883" height="853" alt="image" src="https://github.com/user-attachments/assets/45252a94-3e4c-49d5-a833-c41fbd421eb1" />
<img width="1843" height="687" alt="image" src="https://github.com/user-attachments/assets/9b22c895-4872-404d-88f9-dc3739729be6" />
<img width="1873" height="827" alt="image" src="https://github.com/user-attachments/assets/9249b83b-60c7-4e51-9e0f-566192a6a254" />


STEP 10 - Create Pipeline Job paste git url and select SCM and jenkinsfile as path and ./main
<img width="1891" height="683" alt="image" src="https://github.com/user-attachments/assets/d3959dfe-b08f-47b4-83db-714136b4b8f0" />

STEP 11 - Create Webhoot settings of repo >> enable webhook
<img width="1377" height="885" alt="image" src="https://github.com/user-attachments/assets/f5e92625-03f8-423f-ba1b-d702e8e7c04f" />

STEP 12 - Do a manual Build and Test Pipeline by making changes in hello.sh 
<img width="1901" height="778" alt="image" src="https://github.com/user-attachments/assets/8e25e53d-0b0f-4e5c-921f-3d91027e1754" />
<img width="1882" height="842" alt="image" src="https://github.com/user-attachments/assets/5b945114-2925-4d5f-8814-d4db37e4dd68" />
<img width="1866" height="870" alt="image" src="https://github.com/user-attachments/assets/b904d919-e839-4cc8-ab59-034c4453b5e5" />
<img width="1877" height="753" alt="image" src="https://github.com/user-attachments/assets/c9c3dc2f-3602-4941-9357-dafea3ee325b" />
<img width="1901" height="812" alt="image" src="https://github.com/user-attachments/assets/baa692d3-ff71-4ace-81c1-da8c34fc90b6" />
<img width="1867" height="678" alt="image" src="https://github.com/user-attachments/assets/2ae5e330-5a32-4251-a6a9-4699034220df" />
<img width="1830" height="702" alt="image" src="https://github.com/user-attachments/assets/956bb970-5357-406c-8694-64465ef2bc4b" />


