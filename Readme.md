# LSB Steganography - Stéganographie LSB

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Un projet de stéganographie utilisant la technique LSB (Least Significant Bit) pour cacher et extraire des messages texte dans des images PNG.

A steganography project using the LSB (Least Significant Bit) technique to hide and extract text messages in PNG images.

---

## 📖 Table des Matières / Table of Contents

- [Français](#français)
  - [Description](#description)
  - [Qu'est-ce que la stéganographie LSB ?](#quest-ce-que-la-stéganographie-lsb-)
  - [Fonctionnalités](#fonctionnalités)
  - [Prérequis](#prérequis)
  - [Installation](#installation)
  - [Utilisation](#utilisation)
  - [Les Trois Approches](#les-trois-approches)
  - [Structure du Projet](#structure-du-projet)
- [English](#english)
  - [Description](#description-1)
  - [What is LSB Steganography?](#what-is-lsb-steganography)
  - [Features](#features)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation-1)
  - [Usage](#usage)
  - [The Three Approaches](#the-three-approaches)
  - [Project Structure](#project-structure)

---

# Français

## Description

Ce projet implémente la **stéganographie LSB** pour dissimuler des messages texte dans des images PNG. La stéganographie est l'art de cacher des informations dans d'autres données de manière à ce que leur présence ne soit pas détectable à l'œil nu.

Le projet propose **trois implémentations différentes en C**, chacune utilisant une variante de l'algorithme LSB, ainsi qu'une **interface graphique en Python** (Tkinter) pour faciliter l'utilisation.

## Qu'est-ce que la stéganographie LSB ?

La technique **LSB (Least Significant Bit)** consiste à modifier les bits de poids faible des pixels d'une image pour y cacher de l'information. Ces modifications sont imperceptibles à l'œil humain car elles n'altèrent que très légèrement les couleurs de l'image.

### Principe de fonctionnement :
1. **Encodage** : Les bits du message texte sont insérés dans les bits de poids faible des octets de l'image
2. **Stockage** : La longueur du message est stockée dans les premiers pixels pour faciliter l'extraction
3. **Décodage** : Les bits de poids faible sont extraits et reconvertis en texte

## Fonctionnalités

✅ **Cacher des messages texte** dans des images PNG  
✅ **Extraire des messages cachés** depuis des images PNG  
✅ **Trois algorithmes différents** avec différents niveaux d'optimisation  
✅ **Interface graphique intuitive** (Python/Tkinter)  
✅ **Support des images PNG** avec canal alpha (RGBA)  
✅ **Préservation de la qualité visuelle** de l'image  

## Prérequis

### Pour les programmes C :
- **Compilateur C** (gcc, clang)
- **Bibliothèque libpng** (pour la manipulation d'images PNG)
  ```bash
  # Sur Ubuntu/Debian
  sudo apt-get install libpng-dev
  
  # Sur macOS
  brew install libpng
  
  # Sur Fedora
  sudo dnf install libpng-devel
  ```

### Pour l'interface Python :
- **Python 3.x**
- **Tkinter** (généralement inclus avec Python)
  ```bash
  # Sur Ubuntu/Debian (si nécessaire)
  sudo apt-get install python3-tk
  ```

## Installation

1. **Cloner le dépôt** :
   ```bash
   git clone https://github.com/med-rjili/lsb-steganography.git
   cd lsb-steganography
   ```

2. **Compiler l'un des programmes C** :
   ```bash
   # Première approche (bit par bit)
   gcc encryption_first_approach.c -o test.x -lpng
   
   # Deuxième approche (optimisée avec mapping de caractères)
   gcc encryptin_second_approach.c -o test.x -lpng
   
   # Troisième approche (stockage par nibbles)
   gcc encryption_third_approach.c -o test.x -lpng
   ```

## Utilisation

### Option 1 : Interface Graphique (Recommandé)

1. **Lancer l'interface graphique** :
   ```bash
   python3 interface.py
   ```

2. **Pour cacher un message** :
   - Sélectionner l'option "Cacher"
   - Entrer le chemin de l'image source (ex: `jus.png`)
   - Entrer le chemin du fichier texte contenant le message (ex: `message.txt`)
   - Entrer le chemin de l'image de sortie (ex: `output.png`)
   - Cliquer sur "Exécuter"

3. **Pour extraire un message** :
   - Sélectionner l'option "Extraire"
   - Entrer le chemin de l'image contenant le message caché
   - Entrer le chemin du fichier de sortie pour le texte extrait
   - Cliquer sur "Exécuter"

### Option 2 : Ligne de Commande

**Pour cacher un message** :
```bash
./test.x image_source.png message.txt image_sortie.png
```

**Pour extraire un message** :
```bash
./test.x image_avec_message.png texte_extrait.txt
```

### Exemple Pratique

```bash
# 1. Créer un fichier texte avec votre message secret
echo "Ceci est un message secret!" > secret.txt

# 2. Cacher le message dans l'image
./test.x jus.png secret.txt jus_modifie.png

# 3. Extraire le message
./test.x jus_modifie.png message_recupere.txt

# 4. Vérifier le contenu
cat message_recupere.txt
```

## Les Trois Approches

### 1️⃣ Première Approche (`encryption_first_approach.c`)
**Méthode : Bit par bit**

- Insère chaque bit du texte dans le bit de poids faible de chaque octet de l'image
- **Avantages** : Très sécurisé, modifications minimales
- **Inconvénients** : Utilise beaucoup d'espace (8 octets par caractère)
- **Capacité** : Environ longueur_texte × 8 pixels nécessaires

### 2️⃣ Deuxième Approche (`encryptin_second_approach.c`)
**Méthode : Mapping de caractères optimisé**

- Convertit les caractères en indices (a-z = 0-25, espace = 26, etc.)
- Stocke 5 bits par caractère au lieu de 8
- **Avantages** : Plus efficace en espace, optimisé pour l'alphabet latin
- **Inconvénients** : Jeu de caractères limité (lettres, ponctuation basique)
- **Capacité** : Environ longueur_texte × 5 bits nécessaires

### 3️⃣ Troisième Approche (`encryption_third_approach.c`)
**Méthode : Stockage par nibbles (4 bits)**

- Divise chaque caractère en deux parties de 4 bits (nibbles)
- Utilise 2 octets par caractère
- **Avantages** : Bon compromis entre espace et compatibilité
- **Inconvénients** : Moyenne capacité
- **Capacité** : Environ longueur_texte × 2 pixels nécessaires

### Comparaison des Approches

| Approche | Bits/Caractère | Compatibilité | Efficacité | Recommandation |
|----------|---------------|---------------|------------|----------------|
| Première | 8 bits | Tous caractères | Faible | Messages courts, tous caractères |
| Deuxième | 5 bits | Limité (a-z, ponctuation) | Haute | Messages longs en alphabet latin |
| Troisième | 8 bits (2 nibbles) | Tous caractères | Moyenne | Usage général |

## Structure du Projet

```
lsb-steganography/
│
├── encryption_first_approach.c    # Implémentation bit par bit
├── encryptin_second_approach.c    # Implémentation avec mapping
├── encryption_third_approach.c    # Implémentation par nibbles
├── interface.py                   # Interface graphique Tkinter
├── jus.png                       # Image d'exemple
└── Readme.md                     # Ce fichier
```

## Détails Techniques

### Format de Stockage

Chaque implémentation stocke la longueur du message dans les **3 premiers octets** de l'image :
- Permet de stocker des messages jusqu'à **32 767 caractères** (15 bits)
- Format : 5 bits par octet × 3 octets = 15 bits total

### Limitations

- **Type d'image** : Fonctionne uniquement avec les PNG (format RGBA)
- **Taille maximale** : Dépend de la taille de l'image et de l'approche utilisée
- **Capacité minimale** : L'image doit avoir au moins `longueur_texte × ratio` pixels
  - Approche 1 : ratio = 8
  - Approche 2 : ratio = 5
  - Approche 3 : ratio = 2

### Considérations de Sécurité

⚠️ **Important** : Ce projet est à but éducatif. Pour une vraie sécurité :
- Combiner avec du chiffrement (AES, RSA)
- Utiliser des mots de passe pour protéger les messages
- Ne pas réutiliser la même image multiple fois
- Éviter de compresser les images après encodage

---

# English

## Description

This project implements **LSB steganography** to hide text messages within PNG images. Steganography is the art of concealing information within other data in such a way that its presence is not detectable to the naked eye.

The project offers **three different C implementations**, each using a variant of the LSB algorithm, as well as a **Python graphical interface** (Tkinter) for ease of use.

## What is LSB Steganography?

The **LSB (Least Significant Bit)** technique involves modifying the least significant bits of image pixels to hide information. These modifications are imperceptible to the human eye because they only slightly alter the image colors.

### How it works:
1. **Encoding**: Text message bits are inserted into the least significant bits of the image bytes
2. **Storage**: Message length is stored in the first pixels to facilitate extraction
3. **Decoding**: Least significant bits are extracted and converted back to text

## Features

✅ **Hide text messages** in PNG images  
✅ **Extract hidden messages** from PNG images  
✅ **Three different algorithms** with varying optimization levels  
✅ **Intuitive graphical interface** (Python/Tkinter)  
✅ **PNG image support** with alpha channel (RGBA)  
✅ **Preservation of visual quality** of the image  

## Prerequisites

### For C programs:
- **C Compiler** (gcc, clang)
- **libpng library** (for PNG image manipulation)
  ```bash
  # On Ubuntu/Debian
  sudo apt-get install libpng-dev
  
  # On macOS
  brew install libpng
  
  # On Fedora
  sudo dnf install libpng-devel
  ```

### For Python interface:
- **Python 3.x**
- **Tkinter** (usually included with Python)
  ```bash
  # On Ubuntu/Debian (if needed)
  sudo apt-get install python3-tk
  ```

## Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/med-rjili/lsb-steganography.git
   cd lsb-steganography
   ```

2. **Compile one of the C programs**:
   ```bash
   # First approach (bit by bit)
   gcc encryption_first_approach.c -o test.x -lpng
   
   # Second approach (optimized with character mapping)
   gcc encryptin_second_approach.c -o test.x -lpng
   
   # Third approach (nibble storage)
   gcc encryption_third_approach.c -o test.x -lpng
   ```

## Usage

### Option 1: Graphical Interface (Recommended)

1. **Launch the GUI**:
   ```bash
   python3 interface.py
   ```

2. **To hide a message**:
   - Select the "Cacher" (Hide) option
   - Enter the source image path (e.g., `jus.png`)
   - Enter the text file path containing the message (e.g., `message.txt`)
   - Enter the output image path (e.g., `output.png`)
   - Click "Exécuter" (Execute)

3. **To extract a message**:
   - Select the "Extraire" (Extract) option
   - Enter the path to the image containing the hidden message
   - Enter the output file path for the extracted text
   - Click "Exécuter" (Execute)

### Option 2: Command Line

**To hide a message**:
```bash
./test.x source_image.png message.txt output_image.png
```

**To extract a message**:
```bash
./test.x image_with_message.png extracted_text.txt
```

### Practical Example

```bash
# 1. Create a text file with your secret message
echo "This is a secret message!" > secret.txt

# 2. Hide the message in the image
./test.x jus.png secret.txt jus_modified.png

# 3. Extract the message
./test.x jus_modified.png recovered_message.txt

# 4. Verify the content
cat recovered_message.txt
```

## The Three Approaches

### 1️⃣ First Approach (`encryption_first_approach.c`)
**Method: Bit by bit**

- Inserts each bit of text into the least significant bit of each image byte
- **Advantages**: Very secure, minimal modifications
- **Disadvantages**: Uses a lot of space (8 bytes per character)
- **Capacity**: Approximately text_length × 8 pixels needed

### 2️⃣ Second Approach (`encryptin_second_approach.c`)
**Method: Optimized character mapping**

- Converts characters to indices (a-z = 0-25, space = 26, etc.)
- Stores 5 bits per character instead of 8
- **Advantages**: More space-efficient, optimized for Latin alphabet
- **Disadvantages**: Limited character set (letters, basic punctuation)
- **Capacity**: Approximately text_length × 5 bits needed

### 3️⃣ Third Approach (`encryption_third_approach.c`)
**Method: Nibble storage (4 bits)**

- Divides each character into two 4-bit parts (nibbles)
- Uses 2 bytes per character
- **Advantages**: Good compromise between space and compatibility
- **Disadvantages**: Medium capacity
- **Capacity**: Approximately text_length × 2 pixels needed

### Approach Comparison

| Approach | Bits/Character | Compatibility | Efficiency | Recommendation |
|----------|---------------|---------------|------------|----------------|
| First | 8 bits | All characters | Low | Short messages, all characters |
| Second | 5 bits | Limited (a-z, punctuation) | High | Long messages in Latin alphabet |
| Third | 8 bits (2 nibbles) | All characters | Medium | General use |

## Project Structure

```
lsb-steganography/
│
├── encryption_first_approach.c    # Bit-by-bit implementation
├── encryptin_second_approach.c    # Mapping implementation
├── encryption_third_approach.c    # Nibble implementation
├── interface.py                   # Tkinter GUI
├── jus.png                       # Sample image
└── Readme.md                     # This file
```

## Technical Details

### Storage Format

Each implementation stores the message length in the **first 3 bytes** of the image:
- Allows storing messages up to **32,767 characters** (15 bits)
- Format: 5 bits per byte × 3 bytes = 15 bits total

### Limitations

- **Image type**: Works only with PNG (RGBA format)
- **Maximum size**: Depends on image size and approach used
- **Minimum capacity**: Image must have at least `text_length × ratio` pixels
  - Approach 1: ratio = 8
  - Approach 2: ratio = 5
  - Approach 3: ratio = 2

### Security Considerations

⚠️ **Important**: This project is for educational purposes. For real security:
- Combine with encryption (AES, RSA)
- Use passwords to protect messages
- Don't reuse the same image multiple times
- Avoid compressing images after encoding

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is open source and available under the MIT License.

## Author

Created by [med-rjili](https://github.com/med-rjili)

---

**Note**: For any questions or issues, please open an issue on GitHub.