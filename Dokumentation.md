<ac:layout><ac:layout-section ac:type="single"><ac:layout-cell>
<h2><strong>Inhaltsverzeichnis</strong></h2>
<p><strong><ac:structured-macro ac:name="toc" ac:schema-version="1" ac:macro-id="12e2eb6c-99a4-439c-9d57-6b44eff90366"><ac:parameter ac:name="minLevel">2</ac:parameter></ac:structured-macro></strong></p></ac:layout-cell></ac:layout-section><ac:layout-section ac:type="single"><ac:layout-cell>
<h2><strong>Ziel:</strong></h2>
<p>Am Ende des Projektes soll eine Website stehen, &uuml;ber der man via Dropdown zwei W&auml;hrungen ausw&auml;hlt sowie einen Umrechnungswert eingibt. Sobald man einen Button dr&uuml;ckt, soll der Wert in den von der einen W&auml;hrung in die andere umgerechnet werden.</p>
<p>Die Quelldateiein findet man in Github unter <a href="https://github.com/TheKillerPepsi/database_project">https://github.com/TheKillerPepsi/database_project</a></p></ac:layout-cell></ac:layout-section><ac:layout-section ac:type="single"><ac:layout-cell>
<h2><strong>Infrastruktur:</strong></h2>
<p>Die Bereitstellung der entsprechenden Dienste funktioniert mithilfe von Containern (Docker-Compose).&nbsp; Skizziert sieht sie wie folgt aus:</p>
<p><ac:image ac:height="250"><ri:attachment ri:filename="datab.jpg" /></ac:image></p>
<h3>Grobe Erl&auml;uterung (Genauere Infos siehe unten):</h3>
<p>Der Python-Container sendet eine Anfrage an die API und bekommt eine Json mit den entsprechenden Daten. Dann pr&uuml;ft Python, ob in der Datenbank des Containers schon Daten vorhanden sind. Falls nicht, macht er einen &quot;Insert&quot; auf die DB, falls doch, ein &quot;Update&quot;. Anschlie&szlig;end greift der Webserver auf die Datenbank mithilfe eines &quot;Selectes&quot; zu, um alle aktuellen Kurse darzustellen. Die Umrechnungen der W&auml;hrungen findet mithilfe einer Prozedur auf der Datenbank statt.</p>
<h3>Versionen:</h3>
<p>Docker: 2.2.0.5 (stable)</p>
<p>Docker-Compose: 3</p>
<p>Python: 3</p>
<p>MySQL: latest (8.0)</p>
<p>Apache: 2.4</p>
<p>PHP: 7</p></ac:layout-cell></ac:layout-section><ac:layout-section ac:type="single"><ac:layout-cell>
<h2><strong>Entwicklungstools</strong></h2>
<p>Zur Entwicklung habe ich als IDE Visual Studio Code benutzt. Zu Konfiguration der Datenbank habe ich Anfangs das Webtool &quot;Adminer&quot; genutzt, bin dann aber relativ schnell auf das Clientprogramm MySQL Workbench gewechselt.</p></ac:layout-cell></ac:layout-section><ac:layout-section ac:type="single"><ac:layout-cell>
<h2><strong>Docker</strong></h2>
<p><br /></p>
<p>Vorgefertigt habe ich den Datenbanken- und Webserver von Dockerhub genutzt:</p>
<p><a href="https://hub.docker.com/r/webdevops/php-apache">https://hub.docker.com/r/webdevops/php-apache</a></p>
<p><a href="https://hub.docker.com/_/mysql">https://hub.docker.com/_/mysql</a></p>
<p>F&uuml;r den Pythoncontainer habe ich ein eigenes Image auf Ubuntubasis erstellt (siehe unten).</p>
<p><br /></p>
<p>Die docker-compose sieht wie folgt aus:</p><ac:structured-macro ac:name="code" ac:schema-version="1" ac:macro-id="3eb897d0-cae0-4e30-84df-8003ffc5f67a"><ac:parameter ac:name="language">yml</ac:parameter><ac:parameter ac:name="collapse">true</ac:parameter><ac:plain-text-body><![CDATA[version: '3'

services: 

    web:
        hostname: web
        container_name: php_web
        image: webdevops/php-apache
        volumes:
        - .\webserver_data\:/var/www/html
        ports:
            - "80:80"
            - "443:443"
        links: 
            - sql
        depends_on:
            - sql
        environment: 
             WEB_DOCUMENT_ROOT: /var/www/html
    sql:
        hostname: sql
        container_name: sql
        image: "mysql:latest"
        command:
            --default-authentication-plugin=mysql_native_password
        restart: always
        environment:
             MYSQL_ROOT_PASSWORD: "1234"
             MYSQL_DATABASE: "db.project"
             MYSQL_USER: "python"
             MYSQL_PASSWORD: "python"
        volumes:
            - .\mysql_data\:/var/lib/mysql
        ports:
            - "3306:3306"
        expose:
            - "3306"
    python:
        container_name: python
        build: 
            context: .\python_data\
            dockerfile: Dockerfile-py
        links: 
            - sql
        depends_on: 
            - sql

   # networks:
    #frontend:
     #   driver: bridge]]></ac:plain-text-body></ac:structured-macro>
<p><br /></p>
<p><br /></p></ac:layout-cell></ac:layout-section><ac:layout-section ac:type="single"><ac:layout-cell>
<h2><strong>API</strong></h2>
<p><br /></p></ac:layout-cell></ac:layout-section><ac:layout-section ac:type="single"><ac:layout-cell>
<h2><strong>Python-Service</strong></h2></ac:layout-cell></ac:layout-section><ac:layout-section ac:type="single"><ac:layout-cell>
<h2><strong>MySQL</strong></h2></ac:layout-cell></ac:layout-section><ac:layout-section ac:type="single"><ac:layout-cell>
<h2><strong>Webserver</strong></h2></ac:layout-cell></ac:layout-section></ac:layout>