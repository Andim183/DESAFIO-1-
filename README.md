CREATE TABLE generos (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(50),
    descricao TEXT
);

CREATE TABLE autores (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(100),
    pais VARCHAR(50),
    ano_nascimento INT
);

CREATE TABLE livros (
    id SERIAL PRIMARY KEY,
    titulo VARCHAR(200),
    ano_publicacao INT,
    preco DECIMAL(10,2),
    paginas INT,
    id_autor INT REFERENCES autores(id),
    id_genero INT REFERENCES generos(id),
    disponivel BOOLEAN
);

CREATE TABLE emprestimos (
    id SERIAL PRIMARY KEY,
    id_livro INT REFERENCES livros(id),
    nome_leitor VARCHAR(100),
    cidade VARCHAR(80),
    data_emprestimo DATE,
    data_devolucao DATE
);
