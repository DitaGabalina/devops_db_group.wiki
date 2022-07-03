Lai startētu Terraform nepieciešams atvērt terraform direktorijas root esošo failu terraform.tfvars un veikt izmaiņas lai pielāgotos jaunai infrastruktūrai.
• region = norādīt ec2 reģionu kurā tiks startēts vpc un ec2 instances
• availability zones = mainot reģionu nepieciešams mainīt arī availability zonas.
• instance_type = mainīt instances tipu atkarība pēc noslodzes un nepieciešamības
• aws-private-key-location = jānorāda ceļš uz privāto atslēgu kas tiek izmantota lai pieslēgtos pie instancēm un tika veidot AWS key-pairs
• aws-access-key-name = jānorāda AWS key-pair nosaukums kurš tiek izmantots lai slēgtos pie instancēm. Šim ir jasakrīt ar norādīto privāto atslēgu aws-private-key-location

Papildus nepieciešams ģenerēt ssh atslēgas un tā ielādēšanas skriptu. terraform/assets/secrets jāsatur secret-key.pem, kas būs privātā atslēga ko izmantos ansible master lai slēgtos pie ansible hosts. public-key.pub, kas būs publiskā atslēga kas tiks ielādēta ansible hosts lai pieņemtu ssh savienojumus no ansible master. install-ssh_key.sh Šeit ir jābūt norādītam kommandam lai importētu ģenerēto publisko atslēgu.

Powershell kommandas izmantotas lai ģenerētu nepieciešamos failus iekš secrets.
Palaist no projekta root direktorijas un tad ja secrets mape neeksistē!:

mkdir .\terraform\assets\secrets | cd
ssh-keygen -t rsa -N -q -f secret-key.pem -N '""'
ren .\secret-key.pem.pub public-key.pub
echo "#!/bin/bash" >> install-ssh_key.sh ; echo "echo '$(cat public-key.pub)' >> /home/ubuntu/.ssh/authorized_keys" >> install-ssh_key.sh