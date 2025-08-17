# criar o ambiente virtual:
python -m venv venv

# ativar o ambiente virual
venv/Scripts/activate

# instalar o Django
pip install django

# criar o projeto no Django
django-admin startproject project .

# colocar no ar a aplicação em desenvolvimento
python manage.py runserver

# configurar o git
git config --global user.name 'Seu nome'
git config --global user.email 'seu_email@gmail.com'
git.config --global init.defaultBranch main
git init
git add .
git commit -m 'Mensagem'