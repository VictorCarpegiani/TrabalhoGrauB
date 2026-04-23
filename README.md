Simulador de Memória Virtual com MMU

O sistema simula:

Memória virtual
Memória principal
Tabela de páginas
Tradução de endereços
Algoritmo de substituição FIFO


O sistema simula o seguinte fluxo:

-Um processo gera um endereço virtual
    A MMU divide o endereço em:
      Número da página
        Deslocamento
          A tabela de páginas é consultada
            Se a página estiver na memória:
              O endereço físico é calculado
                Se não estiver:
                  Ocorre page fault
                A página é carregada na memória principal
                  Se necessário, ocorre substituição via FIFO


Para executar apenas rode o codigo.
