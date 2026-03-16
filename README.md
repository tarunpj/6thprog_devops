COMMANDS:

 1)git config --global user.name "GitHub account name"
 2)git config --global user.email "GitHub email ID"
 3)git init
 
 
   The output look like this:
 Initialized empty Git repository in /home/student/1CR23CS199/sixth-prog/.git/
student@csel506sys26-OptiPlex-3090:~/1CR23CS199/sixth-prog$ git add pom.xml
student@csel506sys26-OptiPlex-3090:~/1CR23CS199/sixth-prog$ git add src
student@csel506sys26-OptiPlex-3090:~/1CR23CS199/sixth-prog$ ssh-keygen -t ed25519 -C "GitHub email ID"
Generating public/private ed25519 key pair.
Enter file in which to save the key (/home/student/.ssh/id_ed25519): 
/home/student/.ssh/id_ed25519 already exists.
Overwrite (y/n)? y
Enter passphrase (empty for no passphrase): (just click enter, no need to add any passkey or anything) 
Enter same passphrase again: 
Your identification has been saved in /home/student/.ssh/id_ed25519
Your public key has been saved in /home/student/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:5mk5rgqGzbA6KJl2FH5e9h4Q/dDcA6V49SP4JbtQgno GitHub email ID
The key's random image is:
+--[ED25519 256]--+
|           ..o   |
|        . = * .  |
|       . = B * + |
|   .    o + + * .|
|. . .  oSE o o   |
| * o . =oo  . .  |
|+o* o o B.   .   |
|Bo o . o o.      |
|+.. ....o.       |
+----[SHA256]-----+



 4)sudo cat /home/student/.ssh/id_ed25519.pub
  you will get ssh keyword , use it in github to create repository(there is an inbuilt option to add that)
  
 5)git commit -m "Integrating Jenkins with Maven"
 6)git remote add origin git@github.com:tarunpj/6thprog_devops(the last part is reposiory name)
  
 7)git config --global push.autoSetupRemote true
 8)git branch
  9)git branch -M main
 10) git branch
 11) git push origin main(repository created and file uploaded)
  
  
  How to login to Jenkins Dashoboard?
  The jenkin dashboard runs at a local host 8080
  type that in address with user name admin and get password from terminal through the command
  sudo cat /var/lib/jenkins/secrets/initialAdminPassword
  go back to jenkins dashboard-> go to newitem -> give name -> new pipeline -> paste the script there and click on build 
  
  
  pipeline 
{
    agent any
    stages
    {
        stage("Checkout")
        {
            steps
            {
                git branch: "main", url :"https://github.com/tarunpj/6thprog_devops.git"
            }
        }
        
        stage("Build")
        {
            steps
            {
                sh "mvn clean package"
            }
        }
        
        stage("Test")
        {
            steps
            {
                sh "mvn test"
            }
        }
    }
}  click save and then click on build now. It will start bulding , then go click on the two options placed under the three dot.
