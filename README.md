Laboratório1 — TryHackMe, Linux Server Forensics


Parte 1 — Quem bateu à porta (Tarefa 2)

1.1.	Vá para a pasta dos livros do Apache e veja o que lá está.

	Comando: cd /var/log/apache2
                                          ls -la
	Resposta:    

•	cd /var/log/apache2 - Este Comando nos é apresentado todas as pastas de registo contida no Servidor Apache2.
•	Ls -  lista os ficheiros e as pastas existentes neste diretório.
•	-la apresenta informações de forma mais detalhadas

1.2.	Liste os cartões de visita (User-Agent) diferentes e quantas vezes aparece cada um.

	Comando: cut -d'"' -f6 access.log | sort | uniq -c | sort -rn
	Resposta:  
São apresentados uma lista dos cartões de Visita (User – Agent) , número de vezes que aparecem e em browser diferente de forma detalhadas:

1.3.	Que IP usou essas ferramentas, e a que horas começou?

	Comando: grep -a "Nmap" access.log | cut -d' ' -f1,4 | head -3

	Resposta: 

Neste comando mostra o conjunto de Ips, bem como data e horas que cada um  foi utilizado. 

1.4.	 Que caminho estranho pediu o Nmap?

	Comando: grep -a "Nmap" access.log | cut -d' ' -f7 | sort -u

	Resposta: 

Lista um conjunto de caminho percorrido, bem como as Nmap solicitou de forma bem estranho. 


Parte 2 — Por onde entrou (Tarefa 3)

2.1. Abra o site no browser da AttackBox ( http://<IP_DA_MÁQUINA> ) e descubra que página deixa enviar ficheiros.
	Comando: curl http://10.129.147.165/resources/development/2021/docs/SECURITY.md 
	Resposta:
Ao executar esta comando nos é facultado o nome da pessoa que entrou no servidor e neste caso é o Fred.
2.2. Quem enviou dados para essa página? Os envios aparecem como POST.
	Comando: grep -a "POST" access.log | cut -d' ' -f1,4,6,7,9
	Resposta: 
Quem enviou os dados foi Contact.php através do seguintes método: <form action="contact.php" method="POST" enctype="multipart/form-data", conforme a imagem a seguir.

2.3. O scanner de pastas encontrou páginas escondidas que existem (código 200). Veja quais são e leia o documento esquecido que lá está.
	Comando: grep -ai "dirbuster" access.log | grep '" 20
 
 Documento esquecido procut

curl http://127.0.0.1/<caminho_encontrado>


	Resposta
 

2.4. Procure outros visitantes que não são browsers (por exemplo, curl ). De que IP vieram e a que horas?





Parte 3 — Como ficou lá dentro (Tarefa 4)
3.1. Veja a agenda de tarefas automáticas, sem os comentários.

	Comando: grep -v '^#' /etc/crontab
	Resposta 
3.2. Explique por palavras suas essa linha: de quanto em quanto tempo corre, com que conta,que comando (e opção) usa e para que IP e porta liga.
  Este comando, mostra os caminhos para o ficheiro que tenho uma tarefa agendada no sistema num período de 6 em 6 minuto com uma conta: root em que o comando utilizado é: cd / && run-parts --report /etc/cron.hourly para o IP: 192.168.56.206 e porta:1234

Parte 4 — Quem é o dono falso (Tarefa 5)
4.1. Procure as contas com a chave mestra (UID 0).
	Comando: awk -F: '$3 == 0' /etc/passwd 
	Resposta: 

4.2. Porque é que esta conta é tão perigosa? O que tem de estranho o 2.º campo da linha(onde normalmente está um x )?
a)	Porque é que esta conta é tão perigos – 
A conta tem UID 0 e GID 0, o que significa que tem os mesmos privilégios que o utilizador root. Mesmo tendo o nome root2, o sistema reconhece-a como um administrador, permitindo-lhe aceder, alterar ou apagar qualquer ficheiro, instalar programas e controlar todo o servidor. Isto pode ser perigoso, pois um atacante pode utilizar esta conta para manter o acesso ao sistema, mesmo que a falha inicial seja corrigida.
b)	O que tem de estranho o 2.º campo da linha(onde normalmente está um x )
	O que é normal: O carácter x indica que a palavra-passe está encriptada e guardada num ficheiro protegido e restrito apenas ao administrador (/etc/shadow).
	O que tem de estranho: Em vez do x, está lá diretamente o hash (a palavra-passe encriptada) WVLY0mgH0RtUI.
	Porque é um risco grave: Como o ficheiro /etc/passwd pode ser lido por qualquer utilizador do sistema (não é secreto), qualquer pessoa pode copiar esse hash e tentar descobrir a palavra-passe original através de ataques de força bruta (cracking offline). Além disso, confirma que a conta não foi criada pelos comandos normais do sistema (como useradd), mas sim injetada manualmente pelo atacante diretamente no ficheiro.


Parte 5 — Quando (linha temporal)
5.1. Ponha as provas por ordem de hora, numa tabela como esta (as horas do log estão em UTC, +0000

Hora (UTC)	IP	O que aconteceu	Prova (ficheiro e comando
20/Apr/2021:09:53:46	192.168.56.24	Pedido POST à raiz (/) e tentativa de acesso a /sdk (erro 404	access.log.1 · grep -a "POST" access.log.1
20/Apr/2021:09:57:40	192.168.56.24	Submissão de dados (POST) na página /contact.php	access.log.1 · grep -a "POST" access.log.1
20/Apr/2021:09:59:45	192.168.56.24	Nova submissão de dados (POST) na página/ contact.php	access.log.1 · grep -a "POST" access.log.1
20/Apr/2021:09:59:53	192.168.56.24	Terceira submissão de dados (POST) na página/contact.php	access.log.1 · grep -a "POST" access.log.1

5.2. Escreva duas ou três recomendações para a ACME (o que corrigir para isto não voltar a acontecer).
1.	Restringir acessos e bloquear força bruta: Implementar políticas de bloqueio temporário de conta após várias tentativas falhadas de login,

2.	Configurar uma firewall aplicacional para bloquear automaticamente ferramentas de reconhecimento (scanners) e garantir que o servidor e os serviços estão atualizados.


