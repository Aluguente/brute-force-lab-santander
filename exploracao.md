\# Exploração — Brute Force no FTP



Após a etapa de enumeração, foi iniciada a fase de exploração, com foco em falhas de autenticação no serviço FTP.



\## Preparação



Foram criadas duas wordlists:

\- `user.txt` — contendo possíveis usuários

\- `pass.txt` — contendo possíveis senhas



Essas listas foram geradas utilizando o comando `echo` com redirecionamento para arquivos.



\## Ataque de Força Bruta



Com as wordlists prontas, foi utilizado o Medusa para testar automaticamente combinações de usuários e senhas no serviço FTP:



medusa -h <IP\_DO\_ALVO> -U user.txt -P pass.txt -M ftp -t 6

### Explicação dos Parâmetros



\- `-h` → Define o host alvo (IP do servidor).

\- `-U` → Indica o arquivo contendo a lista de usuários.

\- `-P` → Indica o arquivo contendo a lista de senhas.

\- `-M` → Especifica o módulo/serviço a ser atacado (neste caso, FTP).

\- `-t` → Define o número de tentativas simultâneas (threads).

## Resultado



O ataque de força bruta foi bem-sucedido, resultando na descoberta de credenciais válidas para acesso ao servidor FTP.



Esses logins bem-sucedidos demonstram a fragilidade da autenticação do serviço e confirmam a vulnerabilidade explorada neste ambiente controlado.





