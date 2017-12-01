# Commits
## commit a29328902afa56270e7a94df600ca0b9fa781596
### user : AnthonyTailer 
### Mensagem:
Issue: #5 fix - Laravel Controller changes
###  Mudanças a serem submetidas:
* 	modified:   backend/app/Http/Controllers/ApartamentController.php
* 	modified:   backend/app/Http/Controllers/UsersController.php
### 2 Arquivos modificados - 14 adições e 18 deleções
![commit 1# ](http://ap.imagensbrasil.org/images/2017/11/30/Screenshot-from-2017-11-30-21-12-44.png)

## commit 334898a906dc49f620ac212086e0ab9b86d887c8
### Mensagem:
Adição das funcionalidades relacionadas a permissões dos usuários.
Para isso foi criada um Middleware/CheckAdmin onde é feita a verificação
do tipo do usuário.
Logo, foram alterados os middlwares relacionados a as routes/api para que
seja feita a verificação para determinada rota.

###  Mudanças a serem submetidas:
* new file:   backend/.env
* 	modified:   backend/app/Http/Kernel.php
* 	modified:   backend/app/Http/Middleware/CheckAdmin.php
* 	modified:   backend/routes/api.php
### 4 Arquivos modificados - 90 adições e 50 deleções
![1](http://ap.imagensbrasil.org/images/2017/11/30/123cedea890b20610.png)
![2](http://ap.imagensbrasil.org/images/2017/11/30/2185b47a2556b62dc.png)
![3](http://ap.imagensbrasil.org/images/2017/11/30/3.png)
![4](http://ap.imagensbrasil.org/images/2017/11/30/4.png)
![5](http://ap.imagensbrasil.org/images/2017/11/30/5.png)
![6](http://ap.imagensbrasil.org/images/2017/11/30/6.png)


***

## Issues
## Permissão de usuários
![Permissão](http://ap.imagensbrasil.org/images/2017/11/30/Screenshot-from-2017-11-30-22-03-32.png)

##Refatoração CRUD Alunos - Utilização do Vuex - Frontend
![Crud Alunos](http://ap.imagensbrasil.org/images/2017/11/30/Screenshot-from-2017-11-30-22-02-36.png)