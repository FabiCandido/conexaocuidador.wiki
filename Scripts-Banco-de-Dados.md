Neste documento listamos os scripts utilizados para a criação do banco de dados e a carga dos dados. 
Também listamos os códigos que que fazem a leitura e escrita dos dados utilizados neste projeto.

## Seleção do banco de dados

    USE DATABASE `gdsob982_cc`;

## Criação da tabela de usuários

    CREATE TABLE `users` (
      `id` int(11) NOT NULL AUTO_INCREMENT,
      `nome` varchar(100) COLLATE utf8_unicode_ci NOT NULL,
      `cpf` varchar(11) COLLATE utf8_unicode_ci NOT NULL,
      `email` varchar(100) COLLATE utf8_unicode_ci NOT NULL,
      `endereco` varchar(250) COLLATE utf8_unicode_ci NOT NULL,
      `telefone` varchar(11) COLLATE utf8_unicode_ci NOT NULL,
      `servico` varchar(500) COLLATE utf8_unicode_ci NOT NULL,
      `obs` varchar(500) COLLATE utf8_unicode_ci NOT NULL,
      `datainc` date NOT NULL,
      `datalogin` date NOT NULL,
      `hashlink` varchar(500) COLLATE utf8_unicode_ci NOT NULL,
      PRIMARY KEY (`id`),
      UNIQUE KEY `cpf` (`cpf`)
    ) ENGINE=InnoDB AUTO_INCREMENT=13 DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

## Carga de dados

    INSERT INTO gdsob982_cc.users (nome,cpf,email,endereco,telefone,servico,obs,datainc,datalogin,hashlink) VALUES
             ('Marcio Smith','02775340546','smith@tismith.com.br','Avenida das Araucárias, 697','11981674308','Cuidador / acompanhante','Cuidador de idosos. Auxilio na higienização, alimentação, troca de roupas, atividades cotidianas, acompanhamento em consultas médicas.','2024-08-14','2024-09-02',''),
             ('tata','18200854060','teste@gmail.com','Av Brasil, 600','11997485216','Técnica de enfermagem','Profissional técnica de enfermagem, capacitada para oferecer o suporte e a atenção que o seu familiar necessita!','2024-08-15','2024-09-02',''),
             ('Robert Plant','31472945018','rplant@fake.com.br','Rua da Escada do Céu, 58','51983569887','Terapeuta Ocupacional','Profissional habilitado em Terapia Ocupacional. Plano de trabalho individualizado.','2024-09-02','2024-09-02',''),
             ('Gabriel','04626220100','gabrielsnaker@gmail.com','Rua Tristão 212','11924130139','Fazer compras','Estou disponível quarta e quinta!','2024-09-03','2024-09-03',''),
             ('João Martins','20347203000','joaomartins@rh.com.br','Rua Sete de Setembro','11 3625-309','Técnico de enfermagem','Fisioterapeuta.','2024-09-04','2024-09-04','');


## Conexão PHP com o banco

    <?php
    $servername = "server host";
    $username = "usuario";
    $password = "senha";
    $dbname = "gdsob982_cc";
    
    try {
        // Criando a conexão com o banco de dados usando PDO
        $conn = new PDO("mysql:host=$servername;dbname=$dbname", $username, $password);
        // Configurando o modo de erro do PDO para exceções
        $conn->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
    } catch(PDOException $e) {
        echo "Erro na conexão: " . $e->getMessage();
        exit(); // Encerrar o script se a conexão falhar
    }
    ?>

## Login de usuário

    <?php
    // Incluindo o arquivo de conexão com o banco de dados
    require 'bd.php';
    
    // Recebendo os dados do formulário via método POST
    $email = $_POST['email'];
    $cpf = $_POST['cpf'];
    
    try {
        // Criando a consulta SQL para verificar o usuário
        $stmt = $conn->prepare("SELECT * FROM users WHERE email = :email AND cpf = :cpf");
        $stmt->bindParam(':email', $email);
        $stmt->bindParam(':cpf', $cpf);
    
        // Executando a consulta
        $stmt->execute();
    
        // Verificando se encontrou algum usuário
        if ($stmt->rowCount() > 0) {
            // Usuário encontrado, iniciar a sessão e redirecionar para a página de bem-vindo
            session_start();
            $_SESSION['cpf'] = $cpf;
            // Atualiza o data de login no BD.
            $datalogin = date('Y-m-d');
            $updateStmt = $conn->prepare("UPDATE users SET datalogin = :datalogin WHERE cpf = :cpf");
            $updateStmt->bindParam(':datalogin', $datalogin);
            $updateStmt->bindParam(':cpf', $cpf);
            $updateStmt->execute();
            // Redirecionar para a página desejada, por exemplo: bem_vindo.php
            header("Location: editar_perfil.php");
            exit();
        } else {
            // Usuário não encontrado, exibir mensagem de erro
            header("Location: login.php?erro=1");
        }
    } catch (PDOException $e) {
        echo "Erro: " . $e->getMessage();
    }
    
    // Fechando a conexão
    $conn = null;
    ?>

## Cadastro de novo profissional
    <?php
    // Incluindo o arquivo de conexão
    require 'bd.php';
    
    // Recebendo os dados do formulário via método POST
    $nome = $_POST['nome'];
    $cpf = $_POST['cpf'];
    $email = $_POST['email'];
    $endereco = $_POST['endereco'];
    $telefone = $_POST['telefone'];
    $servico = $_POST['servico'];
    $obs = $_POST['obs'];
    
    $datainc = date('Y-m-d');
    
    // Verifica se o CPF já existe no banco de dados
    $stmt = $conn->prepare("SELECT COUNT(*) FROM users WHERE cpf = :cpf");
    $stmt->bindParam(':cpf', $cpf);
    $stmt->execute();
    $cpfExistente = $stmt->fetchColumn();
    
    if ($cpfExistente > 0) {
        // CPF já existe, redireciona de volta para a página de cadastro com uma mensagem de erro
        header("Location: login.php?erro=2");
        exit();
    }
    
    // Criando a consulta SQL com Prepared Statements para inserir os dados
    $stmt = $conn->prepare("INSERT INTO users (nome, cpf, email, endereco, telefone, servico, obs, datainc) 
                                       VALUES (:nome, :cpf, :email, :endereco, :telefone, :servico, :obs, :datainc)");
    
    $stmt->bindParam(':nome', $nome);
    $stmt->bindParam(':cpf', $cpf);
    $stmt->bindParam(':email', $email);
    $stmt->bindParam(':endereco', $endereco);
    $stmt->bindParam(':telefone', $telefone);
    $stmt->bindParam(':servico', $servico);
    $stmt->bindParam(':obs', $obs);
    $stmt->bindParam(':datainc', $datainc);
    
    // Executando a consulta
    $stmt->execute();
    
    header("Location: index.php");
    exit();
    
    // Fechando a conexão (opcional, pois o script vai terminar logo em seguida)
    $conn = null;
    ?>


## Edição do perfil de usuário

    <?php
    session_start();
    
    // Verifica se o usuário está logado
    if (!isset($_SESSION['cpf'])) {
        header("Location: login.php");
        exit();
    }
    
    // Incluindo o arquivo de conexão
    require 'bd.php';
    
    // Recebe o cpf do usuário logado
    $cpf = $_SESSION['cpf'];
    
    // Busca os dados do usuário no banco de dados
    $stmt = $conn->prepare("SELECT * FROM users WHERE cpf = :cpf");
    $stmt->bindParam(':cpf', $cpf);
    $stmt->execute();
    $user = $stmt->fetch(PDO::FETCH_ASSOC);
    
    // Se o formulário foi submetido, atualiza os dados do usuário
    if ($_SERVER['REQUEST_METHOD'] === 'POST') {
        $email = $_POST['email'];
        $endereco = $_POST['endereco'];
        $telefone = $_POST['telefone'];
        $servico = $_POST['servico'];
        $obs = $_POST['obs'];
    
        $updateStmt = $conn->prepare("UPDATE users SET email = :email, endereco = :endereco, telefone = :telefone, servico = :servico, obs = :obs WHERE cpf = :cpf");
        $updateStmt->bindParam(':email', $email);
        $updateStmt->bindParam(':endereco', $endereco);
        $updateStmt->bindParam(':telefone', $telefone);
        $updateStmt->bindParam(':servico', $servico);
        $updateStmt->bindParam(':obs', $obs);
        $updateStmt->bindParam(':cpf', $cpf);
    
        if ($updateStmt->execute()) {
            // Atualiza a sessão com o novo email se o email foi alterado
            header("Location: editar_perfil.php?ok=1");
            exit();
        } else {
            echo "Erro ao atualizar os dados.";
        }
    }
    ?>

## Detalhes de um cadastro

    <?php
            require 'bd.php';
    
            if (isset($_GET['id'])) {
                $id = $_GET['id'];
    
                try {
                    $stmt = $conn->prepare("SELECT nome, cpf, email, endereco, telefone, servico, obs, datainc FROM users WHERE id = :id");
                    $stmt->bindParam(':id', $id);
                    $stmt->execute();
    
                    $row = $stmt->fetch(PDO::FETCH_ASSOC);
                    if ($row) {
                        echo "<p><strong>Nome:</strong> " . htmlspecialchars($row['nome']) . "</p>";
                        echo "<p><strong>CPF:</strong> " . htmlspecialchars($row['cpf']) . "</p>";
                        echo "<p><strong>Email:</strong> " . htmlspecialchars($row['email']) . "</p>";
                        echo "<p><strong>Endereço:</strong> " . htmlspecialchars($row['endereco']) . "</p>";
                        echo "<p><strong>Telefone:</strong> <a href='https://api.whatsapp.com/send?phone=55" . $row['telefone'] . "&text=Olá%20Cuidador " .$row['nome'] . ",%20você%20pode%20me%20ajudar?'>" . htmlspecialchars($row['telefone']). "<i class='fab fa-whatsapp' style='color: #25D366;'></i></a></p>";
                        echo "<p><strong>Serviço:</strong> " . htmlspecialchars($row['servico']) . "</p>";
                        echo "<p><strong>Observações:</strong> " . htmlspecialchars($row['obs']) . "</p>";
                        echo "<p><strong>Data de Cadastro:</strong> " . htmlspecialchars(date('d/m/Y', strtotime($row['datainc']))) . "</p>";
                    } else {
                        echo "<p>Aguardando cadastros...</p>";
                    }
                } catch (PDOException $e) {
                    echo "<p>Erro ao buscar detalhes: " . $e->getMessage() . "</p>";
                }
            } else {
                echo "<p>ID não fornecido.</p>";
            }
    
            $conn = null;
            ?>

## Listagem dos profissionais

    <?php
             
                require 'bd.php';
    
                try {
                    $stmt = $conn->prepare("SELECT id, nome, cpf, email, endereco, telefone, servico, datainc FROM users order by nome");
                    $stmt->execute();
    
                    while ($row = $stmt->fetch(PDO::FETCH_ASSOC)) {
                        echo "<tr>";
                        echo "<td><a href='detalhes_cadastro.php?id=" . $row['id'] . "'>" . htmlspecialchars($row['nome']) . "</a></td>";
                        echo "</tr>";
                    }
                } catch (PDOException $e) {
                    echo "<tr><td colspan='7'>Erro ao buscar cadastros: " . $e->getMessage() . "</td></tr>";
                }
    
                $conn = null;
                ?>

