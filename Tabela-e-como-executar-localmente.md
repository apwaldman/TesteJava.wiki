
Observação sobre o banco de dados: o banco mysql está hospedado (mysql.waldmanpsicologia.com.br). Abaixo o script de criação de tabela serve apenas para seu conhecimento. Não é necessário criar novamente enquanto apontar para o banco hospeado.


CREATE TABLE `product` (
 `id` BigInt NOT NULL,
 `name` VARCHAR(255) NULL,
 `description` VARCHAR(255) NULL,
 `value` FLOAT8 NULL,
 PRIMARY KEY (`id`));

 ALTER TABLE `product`
 CHANGE COLUMN `id` `id` BigInt(11) NOT NULL AUTO_INCREMENT ,
 ADD UNIQUE INDEX `id_UNIQUE` (`id` ASC);


Para executar o programa você precisa:

Instalar sts
Instalar e configurar maven
com.product -> ProductApplication.java -> btn direito escolher run as springboot app 
