\# Enumeração



A etapa de enumeração teve como objetivo identificar serviços ativos, versões em execução e possíveis vetores de ataque no alvo (Metasploitable).



Foi utilizada a ferramenta Nmap para varredura direcionada das principais portas conhecidas:



```bash

nmap -sV -p 21,22,80,139,445 <IP\_DO\_ALVO>





Serviços Identificados



21/tcp — FTP (vsftpd 2.3.4)



22/tcp — SSH (OpenSSH 4.7p1)



80/tcp — HTTP (Apache 2.2.8)



139/445 — SMB (Samba 3.X - 4.X)



Após a identificação da porta aberta, foi realizada tentativa de conexão manual ao FTP para confirmar acessibilidade:



ftp <IP\_DO\_ALVO>



A conexão foi bem sucedida e requer senha para autenticação



\## Conclusão



Nesta etapa foram identificados serviços ativos, portas abertas e versões em execução no alvo, permitindo a definição do vetor de ataque.



A enumeração é uma fase essencial do pentest, pois fornece as informações necessárias para direcionar a exploração de forma precisa e eficiente.

