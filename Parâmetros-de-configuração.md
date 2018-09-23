<h3 id="bkmrk-vari%C3%A1veis-de-ambien">Vari&aacute;veis de ambiente</h3>
<p id="bkmrk-para-a-inicializa%C3%A7%C3">Para a inicializa&ccedil;&atilde;o do servidor de aplica&ccedil;&atilde;o as configura&ccedil;&otilde;es de ambiente podem ser definidas em arquivos de configura&ccedil;&atilde;o da aplica&ccedil;&atilde;o, em vari&aacute;veis de ambiente do sistema operacional ou passadas para o servidor de aplica&ccedil;&atilde;o em sua inicializa&ccedil;&atilde;o. A seguir, listamos as vari&aacute;veis e valores de exemplo.</p>
<h4 id="bkmrk-obrigat%C3%B3rias">Obrigat&oacute;rias</h4>
<p id="bkmrk-defini%C3%A7%C3%A3o-da-fonte">Defini&ccedil;&atilde;o da fonte de dados da aplica&ccedil;&atilde;o (principal):</p>
<ul id="bkmrk-org.apoiasuas.dataso">
<li>org.apoiasuas.datasource=clevercloud_postgre</li>
<li>org.apoiasuas.ds.url=jdbc:postgresql://bemstxtxm1dayhm-postgresql.services.clever-cloud.com:5432/bemstxtxm1dayhm</li>
<li>org.apoiasuas.ds.username=uqupfxoijo5ecvvkw3cj</li>
<li>org.apoiasuas.ds.password=xxx</li>
<li>org.apoiasuas.ds.maxActive=3</li>
</ul>
<p id="bkmrk-outras%3A">Outras:</p>
<ul id="bkmrk-org.apoiasuas.caminh">
<li>org.apoiasuas.caminhoRepositorio=repositorio-fs-prod</li>
<li>org.apoiasuas.sabotagem=false</li>
<li>user.timezone=America/Sao_Paulo</li>
</ul>
<h4 id="bkmrk-opcionais">Opcionais</h4>
<p id="bkmrk-defini%C3%A7%C3%A3o-da-fonte-0">Defini&ccedil;&atilde;o da fonte de dados da aplica&ccedil;&atilde;o de demonstra&ccedil;&atilde;o (caso esteja instalada):</p>
<ul id="bkmrk-demo_org.apoiasuas.c">
<li>demo_org.apoiasuas.caminhoRepositorio=repositorio-fs-demo</li>
<li>demo_org.apoiasuas.ds.url=jdbc:postgresql://bvpuodmeyqud0kz-postgresql.services.clever-cloud.com:5432/bvpuodmeyqud0kz</li>
<li>demo_org.apoiasuas.ds.username=ubj3r9q53kjn3lwndkg5</li>
<li>demo_org.apoiasuas.ds.password=xxx</li>
</ul>
<p id="bkmrk-defini%C3%A7%C3%A3o-da-fonte-1">Defini&ccedil;&atilde;o da fonte de dados para armazenamento de logs estat&iacute;sticos da aplica&ccedil;&atilde;o principal (caso o recurso esteja habilitado):</p>
<ul id="bkmrk-org.apoiasuas.ds.url">
<li>org.apoiasuas.ds.url_logs=jdbc:postgresql://bcxpj29zvmrjzfl-postgresql.services.clever-cloud.com:5432/bcxpj29zvmrjzfl</li>
<li>org.apoiasuas.ds.username_logs=uwbhk7dyxjsqyljjw0qj</li>
<li>org.apoiasuas.ds.password_logs=xxx</li>
</ul>