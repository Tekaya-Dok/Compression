# Guide : Changer le mot de passe root & Compression sous Linux

## 🔑 Changer le mot de passe root

1. **Changer la disposition du clavier**
    ```bash
    loadkeys fr
    ```
2. **Remonter la racine en lecture/écriture**
    ```bash
    mount -o remount,rw /
    ```
3. **Changer le mot de passe root**
    ```bash
    passwd
    ```
4. **Forcer le relabeling SELinux (si applicable)**
    ```bash
    touch /.autorelabel
    ```
5. **Redémarrer la machine**
    ```bash
    /usr/sbin/reboot -f
    ```
6. **Pendant le redémarrage :**
    - Appuyer sur `e` dans GRUB.
    - Avant la ligne commençant par `init`, ajouter :
      ```
      init=/bin/bash
      ```

---

## 📦 Compression

### Partie 1 : Outils de base

#### 1. Installation
```bash
dnf install gzip bzip2
```

#### 2. Archivage
```bash
mkdir /rep
tar -cvf archive.tar /rep   # -c : créer, -v : verbeux, -f : fichier
```

#### 3. Compression
- Avec **gzip** :
  ```bash
  gzip archive.tar
  # Résultat : archive.tar.gz
  ```
- Avec **bzip2** :
  ```bash
  bzip2 archive.tar
  # Résultat : archive.tar.bz2
  ```

#### 4. Décompression
- Avec **gunzip** :
  ```bash
  gunzip archive.tar.gz
  ```
- Avec **bunzip2** :
  ```bash
  bunzip2 archive.tar.bz2
  ```

#### 5. Extraction
```bash
tar -xf archive.tar
```

---

### Partie 2 : Utilisation de tar avec compression intégrée

#### A) Avec **gzip**

1. **Créer une archive compressée**
    ```bash
    tar -czf archive.tar.gz /rep
    # -z : utilise gzip
    # archive.tgz est aussi possible
    ```

2. **Lister le contenu**
    ```bash
    tar -tzf archive.tar.gz
    ```

3. **Décompresser**
    - Dans le répertoire courant :
      ```bash
      tar -xzf archive.tar.gz
      ```
    - Dans un répertoire spécifique :
      ```bash
      tar -xzf archive.tar.gz -C /dest
      ```

#### B) Avec **bzip2**

1. **Créer une archive compressée**
    ```bash
    tar -cjf archive.tar.bz2 /rep
    # -j : utilise bzip2
    ```

2. **Lister le contenu**
    ```bash
    tar -tjf archive.tar.bz2
    ```

3. **Décompresser**
    - Dans le répertoire courant :
      ```bash
      tar -xjf archive.tar.bz2
      ```
    - Dans un répertoire spécifique :
      ```bash
      tar -xjf archive.tar.bz2 -C /dest
      ```

---

## 📊 Tableau comparatif des commandes

| Fonction                | gzip / gunzip           | bzip2 / bunzip2         | tar + gzip (`-z`)         | tar + bzip2 (`-j`)        |
|-------------------------|-------------------------|-------------------------|---------------------------|---------------------------|
| Installation            | `dnf install gzip`      | `dnf install bzip2`     | `dnf install tar gzip`    | `dnf install tar bzip2`   |
| Compression             | `gzip fichier`          | `bzip2 fichier`         | `tar -czf archive.tar.gz` | `tar -cjf archive.tar.bz2`|
| Décompression           | `gunzip fichier.gz`     | `bunzip2 fichier.bz2`   | `tar -xzf archive.tar.gz` | `tar -xjf archive.tar.bz2`|
| Lister contenu archive  | —                       | —                       | `tar -tzf archive.tar.gz` | `tar -tjf archive.tar.bz2`|
| Extraction archive      | `tar -xf archive.tar`   | `tar -xf archive.tar`   | `tar -xzf archive.tar.gz` | `tar -xjf archive.tar.bz2`|
| Vitesse                 | ⭐⭐⭐⭐☆                   | ⭐⭐⭐☆☆                   | ⭐⭐⭐⭐☆                     | ⭐⭐⭐☆☆                     |
| Taux de compression     | ⭐⭐⭐☆☆                   | ⭐⭐⭐⭐☆                   | ⭐⭐⭐☆☆                     | ⭐⭐⭐⭐☆                     |

---

> **💡 Astuce :**  
> Utilisez `tar` avec les options `-z` (gzip) ou `-j` (bzip2) pour archiver et compresser en une seule commande !
