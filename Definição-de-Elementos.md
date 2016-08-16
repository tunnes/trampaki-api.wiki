## Usuários e Elementos 
Abaixo estão descritos detalhadamente regras, elementos ou situação que compõem a interação do usuário com o sistema em seu todo, isto é tomando como definição de um elemento abstrato um usuário, um método, uma conexão ou até mesmo um recurso que o sistema oferece no decorrer de seu uso via interação de usuários.

>**Usuário prestador de serviço** 

>Deve obrigatoriamente cadastrar seu nome completo, seu país, seu estado, sua cidade, seu bairro, o número de sua residência e seu código postal, ao menos um número de telefone, uma descrição sucinta de seus serviços, ao menos uma categoria de serviço, a distância máxima de atuação tomando como ponto inicial para contagem o endereço fornecido e uma foto de perfil, apenas o complemento de seu endereço, o segundo número de telefone e as outras duas especialidades não são obrigatórias, caso o usuário não cadastre uma foto de perfil o sistema seleciona uma foto padrão.

> **Usuário anunciante** 

>Deve cadastrar obrigatoriamente seu nome completo, seu país, seu estado, sua cidade, seu bairro, o número de sua residência e seu código postal, ao menos um número de telefone, apenas o complemento de seu endereço, o segundo número de telefone, caso o usuário não cadastre uma foto de perfil o sistema seleciona uma foto padrão. Quando efetuado este primeiro cadastro o usuário anunciante deve cadastrar ao menos um anuncio (Definido abaixo), caso contrário o usuário não terá acesso ao sistema.

> **Usuário híbrido** 

>Para se tornar um usuário híbrido é necessário que o usuário tenha se cadastrado previamente em outra categoria, anunciante ou prestador de serviço, caso o mesmo for um anunciante deve fornecer as demais informações relativas à sua especialidade e a descrição de seus serviços, caso o usuário já se encontre como prestador de serviço basta ele criar um anuncio, sendo que estas opções estarão disponíveis na barra lateral esquerda. 

## Anúncios de serviço
O anuncio de um serviço, é composto de informações e vínculos do momento de abertura até o momento de fechamento, sendo estas informações o título do serviço, fotos ilustrativas (não obrigatório) tendo como limite três por anuncio, descrição do serviço a ser executado, e ao menos uma de três categorias de serviço pré-definidas pelo sistema, informações de localização de onde o anuncio se encontra(país, estado, cidade, bairro, número e código postal) e a distancia limite para encontro de prestadores de serviço. Cadastradas estas informações no momento de criação o sistema definira seu estado como anuncio aberto e apenas o anunciante poderá alterar este estado posteriormente. No momento de abertura o anuncio conterá apenas vínculos com informações relativas ao anunciante, abaixo abordaremos os possíveis vínculos previstos.

>**Anúncio Aberto**

>Conterá informações de sua criação e o nome do anunciante, após neste momento o anuncio pode conter diversos vínculos com prestadores de serviço, para que o responsável pelo anuncio possa negociar com todos os vinculados.
 

>**Anúncio fechado**

>Ocorre quando o anunciante já escolheu seu prestador de serviço e o serviço foi executado, nesse momento o anuncio conterá informações do anunciante, e conterá apenas um vínculo com o prestador de serviço responsável pela execução do serviço anunciado, sendo que neste estado o sistema oferece ao usuário anunciante cadastrar um feedback e uma nota (abordados mais abaixo) ao usuário prestador de serviço e este será vinculado ao anuncio fechado e ao perfil do usuário prestador de serviço.   

>**Anúncio excluído**

>Devido a recursos técnicos e orçamentares temporariamente o sistema oferecerá a possibilidade de exclusão total de vínculos e informações relativas ao anuncio, sendo que quando o anuncio é excluído todas as conexões e vínculos relacionados ao mesmo são excluídas. 
 
##Geolocalização
O sistema faz uso de uma interface visual para aprimorar a experiência do usuário em relação a localização de anúncios e prestadores de serviços ao seu redor, para que isso seja possível o sistema projeta um mapa e marcadores com as informações mencionadas acima.

>**O mapa**

>Com a finalidade de simplificar e tornar a experiência de uso mais amigável, o sistema faz uso de um mapa customizado, sendo que em uma abordagem detalhada de seu aspecto visual o mesmo possui em seu centro uma esfera com a imagem de perfil do usuário cadastrada previamente, e ao redor desta se encontram os marcadores com informações simplificadas sobre o anuncio ou o prestador de serviço, sendo assim para visualização completa destas informações é necessário selecionar o marcador e assim criando um marcador expandido.

>**Marcadores**

>Temos como exemplo de nossos marcadores sinalizadores, bandeiras, caixas de informação ou markers, sendo que nossos marcadores conteriam informações resumidas sobre o anuncio como título do serviço e nome do anunciante, caso o marcador tenha a finalidade de identificar um prestador de serviço as informações contidas neste serão o nome do prestador de serviço, a especialidade do mesmo e a foto de perfil.

>**Marcadores expandidos**

>Os marcadores expandidos, para ter acesso a este é necessário selecionar o marcador em questão projetado pelo mapa, sendo assim os marcadores expandidos nada mais são que marcadores comuns, porem contendo todas as informações relativas ao prestador de serviço ou anuncio. O comportamento do mapa e marcadores, nesta situação o comportamento irá variar de acordo com as informações cadastradas pelo usuário ou do anuncio.

> - **Projeção para usuário prestador de serviço**: O mapa ira projetar apenas marcadores com anúncios relacionados à uma das três categorias cadastradas anteriormente e dentro dos parâmetros de distância também cadastrados anteriormente.
 
> - **Projeção para usuário anunciante**: Neste estado o usuário precisa selecionar o anuncio já cadastrado, sendo que o mapa ira projetar apenas marcadores com prestadores de serviços relacionados a ao menos uma das três cadastradas no anuncio e dentro dos parâmetros de distância também cadastrados no momento de cadastro do anuncio, caso o usuário não selecione nenhum anuncio o sistema retornara uma mensagem solicitando a seleção ou a criação de algum anuncio para ter acesso a projeção do mapa.

> - **Projeção para usuários híbridos**: O sistema oferece a condição de quando selecionado a opção “visualizar prestadores de serviço” o mapa retornara apenas marcadores com informações relativas a prestadores de serviços assim como descrito na projeção para usuários anunciantes acima, quando não selecionado, o sistema retorna marcadores com anúncios conforme descrito na projeção para usuários prestadores de serviço. 

##Conexões
Para efetuar a conexão entre o anunciante e o prestador de serviço, é necessário cumprir os parâmetros mencionados acima, sendo que este procedimento é comum a ambos os tipos de usuário, basta que o mapa projete o marcador com o perfil de prestador de serviço ou anuncio a ser selecionado, quando selecionado o sistema cria e envia uma notificação para o usuário prestador de serviço ou proprietário do anuncio selecionado, caso  o mesmo aceite esta solicitação de negociação o sistema proporcionara o vínculo do anunciante com prestador de serviço, ou vice e versa, assim oferecendo a um canal de troca de mensagens possibilitando a devida negociação do serviço em questão, os recursos abaixo são de similar equivalência para os três estados de usuário.

>**Solicitação de Conexão**

>Quando algum usuário seleciona um anuncio ou o perfil de outro usuário ele pode enviar uma solicitação de conexão para negociar seus serviços e afins, caso o usuário aceite o convite ambos terão acesso ao canal de troca de mensagens um com o outro.

>**Notificações**

>Para existir uma notificação é necessário um usuário solicitante, as notificações ficam localizadas no topo da barra vertical direita, e podem ser ignoradas com apenas um clique no botão de fechar, possuem aspecto visual retangular nele contidas a foto de perfil do solicitante, um aviso de conexão e um botão de aceitar ou recusar.    
Canal de troca de mensagens, o sistema oferece como recurso um canal de troca de mensagens entre anunciantes e prestadores de serviço, sendo ele enxuto, ou seja, oferecendo apenas a troca de mensagens de texto com um limite logico de palavras por mensagem.


>**Criação de uma conexão**

>Para o sistema criar uma conexão entre usuários é necessário um usuário prestador de serviço ou anunciante selecione o marcador alheio e o contatado aceitando o contato, sendo que esta situação é obrigatória e temos como contato o anunciante e o prestador de serviço.

>**Exclusão de uma conexão**

>Temos diversas situações para exclusão de uma conexão, tomando como primeira, o usuário prestador de serviço ou anunciante selecione esta ação, o anunciante exclua o anuncio, o anunciante marque o anuncio como efetuado, o prestador de serviço ou anunciante exclua sua conta. 
 
