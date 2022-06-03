![Arhitektūra](https://github.com/DitaGabalina/devops_db_group/blob/7ab04d8134c5354196829a2680dfd3dd7e132392/MD_architect.png)

Arhitektūra
1. Izveidojam divas nodes ar Apache Cassandra (https://cassandra.apache.org/_/index.html). 
2. Izveidojam vienu nodi ar Apache HTTPD serveri un PHP?

Prasības Cassandra:
https://cassandra.apache.org/doc/latest/cassandra/getting_started/installing.html

Ansible Galaxy: https://galaxy.ansible.com/community/cassandra

Demo risinājums
1. Ielādējam kādu atvērto datu kopu (piemēram, https://dati.ur.gov.lv/register/register.csv) vai https://data.gov.lv/dati/lv/dataset/adresu-punkti Cassandra vienā nodē
1. Panākam lai abas Cassandra nodes sasinhronizējas, t.i. dati ir pieejami abās nodēs
1. Pamēģinam parādīt datus ar kādu no programmēšanas valodām (PHP?) no datu bāzes web lapā, izmantojot CQL (https://cassandra.apache.org/doc/latest/cassandra/cql/index.html)
1. Izslēdzam vienu nodi, pārbaudam vai dati joprojām tiek attēloti


Lai izveidotu
1. Izveidojam Terraform skriptu, kas izveido vajadzīgos serverus
1. Izveidojam Ansible skriptu, kas uzliek standartprogrammatūru https://galaxy.ansible.com/community/cassandra
1. Izveidojam datu ielādes skriptu
1. Izveidojam datu parādīšanas skriptu

