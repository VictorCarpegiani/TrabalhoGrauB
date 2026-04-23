Simulador de Memória Virtual com MMU

O sistema simula:

Memória virtual
Memória principal
Tabela de páginas
Tradução de endereços
Algoritmo de substituição FIFO

Descrição:

Este projeto implementa um simulador de memória virtual, onde uma MMU  é responsável por traduzir endereços virtuais em endereços físicos.

Funcionamento:

Um processo gera um endereço virtual. 
A MMU divide esse endereço em número da página e deslocamento. 
Em seguida, consulta a tabela de páginas para verificar se a página já está na memória principal.

Se a página estiver presente, o endereço físico é calculado diretamente.

Se não estiver, ocorre uma falta de página.
Nesse caso, a MMU tenta carregar a página em um frame livre. 
Se não houver espaço disponível, é utilizado o algoritmo FIFO, removendo a página mais antiga da memória.

Ao final da execução, o programa exibe:

Estado da memória principal
Tabela de páginas dos processos
Fila FIFO utilizada na substituição

Configuração do sistema:

Memória virtual: 1 MB
Memória principal: 64 KB
Tamanho da página: 8 KB
Número de frames: 8
Número de páginas: 128

Para executar:

Apenas rode o código.
