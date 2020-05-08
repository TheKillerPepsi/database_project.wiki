
<ol>
<li>&nbsp;Genutzt wurde MySQL mit der MySQL Workbench</li>
<li>Die Seite der aktuellen Devisenkurse lautet:</li>
<li>
<p class="auto-cursor-target"><br /></p><ac:structured-macro ac:name="code" ac:schema-version="1" ac:macro-id="852c3209-29c8-4de1-af5e-1c28a0e26465"><ac:parameter ac:name="language">sql</ac:parameter><ac:plain-text-body><![CDATA[create table tb_devisen (
id int not null primary key auto_increment,
kurs float not null),
waehrung_ISO char(3)not null;]]></ac:plain-text-body></ac:structured-macro>
<p class="auto-cursor-target"><br /></p></li>
<li>
<p class="auto-cursor-target"><br /></p><ac:structured-macro ac:name="code" ac:schema-version="1" ac:macro-id="db058a22-4bc0-4876-b83c-44b8488674a9"><ac:plain-text-body><![CDATA[INSERT INTO tb_devisen(id, waehrung_iso, kurs VALUES DEFAULT, key, value;]]></ac:plain-text-body></ac:structured-macro>
<p class="auto-cursor-target"><br /></p></li>
<li>
<p class="auto-cursor-target"><br /></p><ac:structured-macro ac:name="code" ac:schema-version="1" ac:macro-id="74ae620e-e7ee-4bf1-ba21-98cec01f9b5f"><ac:parameter ac:name="language">sql</ac:parameter><ac:plain-text-body><![CDATA[ Update tb_devisen SET kurs = value WHERE waehrung_iso = key;]]></ac:plain-text-body></ac:structured-macro>
<p class="auto-cursor-target"><br /></p></li>
<li>
<p class="auto-cursor-target">Leider wei&szlig; ich nicht ganz, wie ich diese beiden in eine Formel dingsie:</p><ac:structured-macro ac:name="code" ac:schema-version="1" ac:macro-id="8a616803-8c06-4c81-9e95-24e4d7792258"><ac:parameter ac:name="language">sql</ac:parameter><ac:plain-text-body><![CDATA[SELECT waehrung_iso, (5 / kurs) AS in_Euro FROM `db.project`.tb_devisen WHERE waehrung_iso="HKD"SELECT waehrung_iso, (in_Euro * kurs) AS Ergebnis FROM `db.project`.tb_devisen WHERE waehrung_iso="USD";
]]></ac:plain-text-body></ac:structured-macro>
<p class="auto-cursor-target">Also die Idee, das mit der Stored Procedure zu machen:</p><ac:structured-macro ac:name="code" ac:schema-version="1" ac:macro-id="85cc6ce4-6c94-4260-a471-5f02e476ac40"><ac:plain-text-body><![CDATA[CREATE DEFINER=`root`@`%` PROCEDURE `do_math`(iso_01 varchar(45), iso_02 varchar(45))
BEGIN
DECLARE var_iso_01 double;
DECLARE var_iso_02 double;

SELECT kurs FROM `db.project`.tb_devisen WHERE waehrung_iso = iso_01 INTO var_iso_01;
SELECT CONCAT('The first currency is ', var_iso_01);

SELECT kurs FROM `db.project`.tb_devisen WHERE waehrung_iso = iso_02 INTO var_iso_02;
SELECT CONCAT('The second currency is ', var_iso_02, ' And the second is ', var_iso_02);

END]]></ac:plain-text-body></ac:structured-macro>
<p class="auto-cursor-target"><br /></p></li></ol>