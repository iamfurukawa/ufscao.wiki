
Siga os seguintes passos para disponibilizar o site online.
* Baixe o [projeto](https://github.com/iamfurukawa/ufscao), descompacte-o;
* Se cadastre em algum host gratuito. Utilizamos o br.000webhost.com, o qual vamos explicar os passos;
* Clique no card com o símbolo '+';
* Responda o questionamento do site e clique em next;
* Dê um nome para seu site e uma senha para acesso;
* Clique na opção 'Manage Database' no menu superior;
* Crie um novo database clicando em 'New Database';
* Digite os dados solicitados do banco de dados (nome, usuário e senha);
* No projeto baixado, entre na pasta Application/config, e altere os seguinte:*
	- No arquivo database.php: Altere hostname, username, password, database, com as informações utilizadas no 000webhost;
	- No arquivo config.php: Coloque a URL do seu site em $config['base_url']. Esta url pode ser encontrada no 000webhost na opção 'Settings > General'. Deve ser precedida por https://
* Clique em "Manage" e depois em PhpMyAdmin
* Clique em "SQL" e digite 'use <nome da database>;' dê uma quebra de linha
* Copie o conteúdo do arquivo que está em db/ufscao.sql na pasta do projeto e cole na mesma área em que foi realizado o passo anterior e clique em 'Go'.
* Vá em Settings > General > FTP Details. Nesta seção, você terá informações para pode realizar o upload dos arquivos;
* Baixe um cliente ftp. Nós recomendamos o [FileZilla](https://filezilla-project.org/);
* Use as credenciais encontradas na seção FTP Details, como descrito anteriormente;
* No quadro inferior esquerdo, dê duplo clique na pasta 'public_html';
* No quadro inferior direito, encontre a pasta do projeto, que deve já estar descompactado como descrito no primeiro passo;
* Selecione todos os arquivos, clique com o botão direito e clique na opção upload;
* Aguarde o término. Tende a demorar um pouco.

**OBS:**  Para customizar o site clique [aqui](https://github.com/iamfurukawa/ufscao/wiki/Customização).