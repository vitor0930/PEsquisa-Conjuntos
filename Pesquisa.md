# 1. Tabelas como conjuntos

Em um banco de dados relacional, cada tabela pode ser vista como um conjunto de elementos.

Cada linha (registro) = um elemento do conjunto
Cada tabela = um conjunto de registros

Exemplo:
Tabela Alunos : conjunto de todos os alunos

# 2. Operações de conjuntos em consultas (SQL)

As operações clássicas da teoria de conjuntos aparecem diretamente no SQL:

## União (∪)

Junta resultados de duas consultas (sem repetir)

SELECT nome FROM alunos   
UNION   
SELECT nome FROM professores;

Resultado: conjunto com todos os nomes

## Interseção (∩)

Retorna elementos em comum

SELECT nome FROM alunos    
INTERSECT  
SELECT nome FROM bolsistas;

Apenas quem está nos dois conjuntos

## Diferença (-)

Elementos de um conjunto que não estão no outro

SELECT nome FROM alunos  
EXCEPT  
SELECT nome FROM formados;

## Alunos que ainda não se formaram

# 3. Produto cartesiano

Combina todos os elementos de dois conjuntos

SELECT *  
FROM alunos, cursos;

# 4. Relações (conceito central)

Um banco relacional é baseado em relações, que vêm da teoria de conjuntos:

Uma relação = subconjunto do produto cartesiano
Exemplo:
Alunos x Cursos
Relação: "aluno está matriculado no curso"
# 5. Subconjuntos e filtros (WHERE)

Ao usar WHERE, você está criando um subconjunto:

SELECT * FROM alunos
WHERE idade > 18;

# 6. Chaves e pertencimento
Chave primária : identifica elementos únicos no conjunto
Chave estrangeira : representa relação entre conjuntos
# 7. Álgebra relacional

Toda consulta SQL é baseada em um modelo matemático chamado álgebra relacional, que usa:

Seleção (σ)
Projeção (π)
União (∪)
Diferença (-)
Produto cartesiano (×)
