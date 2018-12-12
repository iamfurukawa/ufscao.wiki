## Logo

Para carregar a imagem desejada como logo, deve-se alterar o nome dela para 'Logo-Pequeno' e a imagem deve ser no formato Png. Com isso feito basta salvar a imagem no local:
	'Application/assets/home/img/Logo-Pequeno.png'

## Textos exibidos na página inicial

É possível alterar os textos exibidos na página inicial por simplesmente alterando os trechos certo dentro do código. Para isso foram demarcados com comentários dentro do código as seções, de forma que se possa de forma redigir a parte desejada. O código da página inicial se encontra em:
	'Application/views/home/index.php' 

**OBS:** Para não exibir uma seção, basta que esta não tenha nenhum texto inserido (exceto em 'quem somos', 'adote' e 'como posso ajudar')

# Dashboard

É possível customizar partes da seção de controle, a seguir é descrito como.
OBS: Eliminar seções do menu lateral não é recomendado, dado que ele está em todas as páginas

## Cores

**Cor do dashboard:** Dentro de 'Application/assets/css/my_style.css' alterar o atributo 'background-color' das classes '.dft-color'(Linha 11) e '.dft-dark'(Linha 15)

**Cor dos botões:** Dentro de 'Application/assets/css/my_style.css' alterar o atributo 'background-color' das classes '.btn-add'(Linha 26) e '.btn-add:hover'(Linha 31).

**Cor dos cartões da Home e da dashboard:** Dentro de 'Application/assets/css/my_style.css' alterar o atributo 'background-color' da classe '.dog-card'(Linha 22). Para mudar a cor do head das tabelas, alterar na classe '.dft-orange'(Linha 18).

Dentro de 'Application/assets/home/css/MyCSS.css' alterar o atributo 'background-color' da classe '.card'(Linha 27). Para alterar a cor dos botões, deve-se alterar o atributo 'background-color' nas linhas 2 e 6. Na classe '.model-content'(Linha 22) é possível mudar mais detalhes alterando os atributos 'background-color' e 'border'.

## Plano de fundo

Para alterar o plano de fundo da tela de login e da página home, salvar a imagem desejada no formato png com o nome 'bkg-login2' em 'Application/assets/images/'.

**OBS:** Para facilitar escolher as cores desejadas, basta pegar o código Hexadecimal da cor neste [link](https://www.quackit.com/css/css_color_codes.cfm)
