# Gestiune Cafenea

## 1. Descrierea proiectului

Proiectul „Gestiune Cafenea” reprezintă o aplicație destinată administrării activității unei cafenele. Aceasta permite gestionarea produselor, comenzilor și angajaților.

## 2. Funcționalități

- Vizualizarea meniului.
- Plasarea comenzilor.
- Gestionarea produselor.
- Gestionarea angajaților.
- Evidența comenzilor.

## 3. Arhitectura modulară

Aplicația este organizată în trei module principale:

- **Interfața utilizatorului (UI)** – permite interacțiunea cu aplicația.
- **Logica aplicației** – gestionează comenzile și operațiile.
- **Baza de date** – stochează informațiile despre produse, comenzi și angajați.

### Schema arhitecturii

```text
       UTILIZATOR
            |
            v
   INTERFAȚA UTILIZATORULUI
            |
            v
      LOGICA APLICAȚIEI
            |
            v
        BAZA DE DATE
```

## 4. Diagrame UML

### Diagrama cazurilor de utilizare
![Use Case](diagrams/Use_Case.png)

### Diagrama de secvență
![Sequence](diagrams/Sequence.png)

### Diagrama de activitate
![Activity](diagrams/Activity.png)

## 5. Prototipul aplicației

[Accesează prototipul Figma](prototype/prototype-link.txt)

## 6. Structura repository-ului

```text
Gestiune-Cafenea/
├── docs/
├── diagrams/
│   ├── Activity.png
│   ├── Sequence.png
│   └── Use_Case.png
├── prototype/
│   └── prototype-link.txt
└── README.md
```

## 7. Tehnologii utilizate

- Git
- GitHub
- PlantUML
- Figma
