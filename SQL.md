## SQL-Statement zum Erstellen der Tabelle
`
CREATE TABLE `db.project`.`tb_devisen` (
`id` INT NOT NULL AUTO_INCREMENT,
`waehrung_iso` VARCHAR(45) NOT NULL,
`kurs` DOUBLE NOT NULL,
PRIMARY KEY (`id`));
`