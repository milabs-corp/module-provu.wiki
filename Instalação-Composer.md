## Instalação via composer
* Para realizar a instalação do modulo será necessário acesso ao CLI do magento2.
* Os comando a seguir devem ser digitados na pasta raiz do projeto Magento 2.x

1. Exemplo Terminal Magento2

![Exemplo terminal CLI magento2](https://lh3.googleusercontent.com/pw/AM-JKLUJD2Cm9WGRpmGWuMGHmigjHkDoUklpciv4ppI75pVX0IyYyfwKOF5Px8WNEmqp2PFLywKVsczOEpGUUDXSqh2HdPjkifqjhMGhLlydeMW38hG2ZDM3r1-WHywDWyqlRgxLht0vfjHw1yK5chPkmVU=w645-h131-no?authuser=0)

* Use o comando `composer require milabs/module-provu` para realizar a instalação.

2. Exemplo do comando no Terminal 

![Exemplo do comando de instalação no Terminal](https://lh3.googleusercontent.com/pw/AM-JKLWZ8A_Ic2mhucyRBjYOg-xdOu1KCmdFom74FD-kExprbOWICPMZRpWKTyYN6pAuze4GYVupn4c-z7PPUio0vAdPVMPV5lpPMsF2bsHzA6VN0v6_OsrV_AZObCnafAFA-ppAJW5a-liGO8AqB7Ew-PM=w533-h87-no)

3. Exemplo do resultado do comando de instalação.

![Exemplo do resultado do comando de instalação](https://lh3.googleusercontent.com/pw/AM-JKLULp7i8b-aIv8CRj28ObMAqYuNRrSiTdVLtRR3oYCCCqefpdz0JQ6bI504FK77AWMdSFvxsf_Y5nnBHQnFVVFZ9dEhacIlfrCJDUmuqfDrbelS3v-co2mpV0Pbc-JKF3WJpQbqBLv-OAxHUSeW5JoE=w805-h661-no)

### Executando comandos Magento para upgrade e compilação dos arquivos.

* Agora precisamos executar os comando de Upgrade e Compilação dos arquivos do modulo.
* Use os 4 comandos abaixo na mesma ordem que estão descritos.

1. Comando de Upgrade: `bin/magento setup:upgrade`

![Exemplo do comando de Upgrade em execução](https://lh3.googleusercontent.com/pw/AM-JKLUi464OjKkqeLLV9ef1iaq3QZ6nDd8y9VqRR1VAxTP35cR_-dZ-b67UV8DbF9zK0gU90bCrFSAHP61aGEzkqQ5wROwYpLfpFvgGEBXmO-h7xcBJsSaVpeiE1k_Rh8gye_Iv5GK3b5qiYKhUX1zpIvE=w805-h119-no)

2. Comando de Compilação: `bin/magento setup:di:compile`

![Exemplo do comando de Compilação no terminal](https://lh3.googleusercontent.com/pw/AM-JKLWXGOhHYxPOdRwMdNlVCvfDjUzvm-J-mT-sw0mELFVX5_Faze5uMBSt7FRvgnj087bFDm8asx8ZvDpGt1l5-c0tbdnvxaMI5t0BZGdDwHQm3j3qwDXlptHTMQ4KMkxonORoqiBCspl-rqBgFw_6b88=w803-h139-no)

3. Compilando arquivos Statics: `bin/magento setup:static-content:deploy -f pt_BR`

![Exemplo do comando de compilação de arquivos statics](https://lh3.googleusercontent.com/pw/AM-JKLViRiFYG6_uO-xUuadezxgPitT23prXSt2XOumMGmUYp7dMLDWNT5o_X56dzxkZ2R4wTRCIC1DgLXhYtEaQQi3ABZ-nRdneXUOeF11y9y_4OvM4eqMRrTmbVqHNuIfpkgAUeq7qAHMKZ_fEBZjEZvo=w804-h177-no)

4. Limpando caches: `bin/magento cache:clean` 

![Exemplo do comando de limpeza de cache](https://lh3.googleusercontent.com/pw/AM-JKLXdWgFAyYs-Hk2A5IKXkmyLwudY3jNQcLQbucosDnktRgVhpJ_mtW21WLeoVMeqelm2W0HxzoS1USZdWRo2W1eU1lxltaYanoYz9gMTY1LzVPI66Bjl9s0zGrWTP_4K8V_W5tt_IupjaqlaKltRO_k=w806-h320-no)

### Instalação Finalizada! Configure seu modulo na administração do Magento2.

[Caminho para configurar o Modulo](https://github.com/milabs-corp/module-provu/wiki/Caminho-para-configura%C3%A7%C3%A3o)

[Configurar o Modulo](https://github.com/milabs-corp/module-provu/wiki/Configur%C3%A7%C3%A3o-do-Modulo)