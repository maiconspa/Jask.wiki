    create database Jask;
    
    use Jask;
    
    create table Usuario(
    nome varchar(60) not null,
    email varchar(200) not null unique,
    telefone varchar(20),
    apelido varchar(20) primary key unique,
    senha varchar(100) not null,
    foto longblob
    );
    
    create table Projeto(
    id_projeto serial,
    nome varchar(30),
    fk_apelido_proprietario varchar(20),
    foreign key (fk_apelido_proprietario) references Usuario(apelido)
    );

    create table Item_usuario_projeto(
    id_item_usuario_projeto  serial,
    fk_apelido_usuario varchar(20),
    fk_id_projeto bigint unsigned,
    foreign key (fk_apelido_usuario) references Usuario(apelido),
    foreign key (fk_id_projeto) references Projeto(id_projeto)
    );

    create table Mensagem(
    id_mensagem serial,
    fk_apelido_remetente varchar(20),
    fk_apelido_destinatario varchar(20),
    texto varchar(600),
    data_hora_envio datetime,
    data_hora_visualizacao datetime,
    estado_visualizacao enum('1','2','3'),
    foreign key (fk_apelido_remetente) references Usuario(apelido),
    foreign key (fk_apelido_destinatario) references Usuario(apelido)
    );

    create table Tarefa(
    id_tarefa serial,
    fk_id_projeto bigint unsigned,
    fk_apelido_proprietario varchar(20),
    estado enum('1' , '2' , '3'),
    titulo varchar(20),
    descricao varchar(250),
    prioridade enum('1' , '2', '3'),
    foreign key (fk_id_projeto) references Projeto(id_projeto),
    foreign key (fk_apelido_proprietario) references Usuario(apelido)
    );

    SET @@GLOBAL.time_zone = '+3:00';

    insert into Item_usuario_projeto values (null,"Bike",1);
    insert into Usuario values ("Davi","davi.maicon@henrique.com","99999-9999","Bike","cemsenha","");
    insert into Projeto values (0,"Projeto-Teste","Bike");
    insert into Tarefa values (null, 1,"Bike", "Pendente", "Tarefa-Teste", "Prepara que agora tem tarefa","1");


    SELECT * FROM Item_usuario_projeto;

    ##formato de data: aaaa-dd-mm
    INSERT INTO Mensagem VALUES (null, "Bike", "Bike","Olá Mensagem do mundo","2019-03-03","2019-02-05","visualizado");
    
    