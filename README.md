# Poradnik dla użytkowników Linuxa/MacOS  (Niżej dla Windowsa)

## W terminalu zapisujemy podając swój email:

```bash
ssh-keygen -t ed25519 -C "twoj_email@example.com"
```
### Klikamy 3 razy enter

```bash
eval "$(ssh-agent -s)"
```

```bash
ssh-add ~/.ssh/id_ed25519
```

```bash
cat ~/.ssh/id_ed25519.pub
```
## Następnie kopiujemy wygenerowany klucz 



--> Wchodzimy na strone Githuba 

--> Klikamy na naszą ikonę profilu

--> wchodzimy w setting

--> klikamy SSH and GPG keys

--> Klikamy New SSH key

--> Nadajemy własny tytył dla klucza oraz wklejamy nasz klucz który wcześniej wygenerowaliśmy 


## Dodatkowo w terminalu wpiszcie sobie:
```bash
git config --global user.name "Wasza nazwa użytkownika"
git config --global user.email "twoj_email@github.com"
```

# Poradnik dla Windowsa 

## Na początku uruchamiamy Powershella jako administrator

```bash
ssh-keygen -t ed25519 -C "twoj_email@example.com"
```

```bash
Start-Service ssh-agent
```
```bash
ssh-add $env:USERPROFILE\.ssh\id_ed25519
```
```bash
type $env:USERPROFILE\.ssh\id_ed25519.pub
```
## Następnie kopiujemy wygenerowany klucz 

--> Wchodzimy na strone Githuba 

--> Klikamy na naszą ikonę profilu

--> wchodzimy w setting

--> klikamy SSH and GPG keys

--> Klikamy New SSH key

--> Nadajemy własny tytył dla klucza oraz wklejamy nasz klucz który wcześniej wygenerowaliśmy 
