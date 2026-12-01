# Μάθημα 8 · Κείμενα & Κρεμάλα · Λύσεις (ΜΟΝΟ καθηγητής, OneDrive)

Όλες έτρεξαν και περνούν τον αυτόματο έλεγχο της σελίδας (✓ Επαληθεύτηκε με εκτέλεση).

## Τάξη (index.html)

### Π1 · Πρώτο και τελευταίο

```python
word = "ROBOTONIO"
print(word[0], word[-1])
```

Έξοδος:

```
R O
```

### Π2 · Πόσα γράμματα;

```python
word = "ROBOTONIO"
print("Η λέξη", word, "έχει", len(word), "γράμματα")
```

Έξοδος:

```
Η λέξη ROBOTONIO έχει 9 γράμματα
```

### Π3 · Κόψε κομμάτια

```python
word = "PROGRAMMING"
print(word[:3])
print(word[3:7])
```

Έξοδος:

```
PRO
GRAM
```

### Π4 · Παλίνδρομο;

```python
print("PYTHON"[::-1])
word = "RADAR"
if word == word[::-1]:
    print(word + ": Παλίνδρομο!")
else:
    print(word + ": Όχι")
```

Έξοδος:

```
NOHTYP
RADAR: Παλίνδρομο!
```

### Π5 · Φωνήεντα με in

```python
word = "PROGRAMMING"
count = 0
for c in word:
    if c in "AEIOU":
        count = count + 1
print("Φωνήεντα:", count)
```

Έξοδος:

```
Φωνήεντα: 3
```

### Π6 · Κεφαλαίο το πρώτο

```python
name = "nikos"
new_name = name[0].upper() + name[1:]
print(new_name)
```

Έξοδος:

```
Nikos
```

### Π7 · Ένα print, δύο γραμμές

```python
print("He said \"Hi!\"\nBye")
```

Έξοδος:

```
He said "Hi!"
Bye
```

### Κ1 · Τι βλέπει ο παίκτης

```python
secret = "PYTHON"
guessed = "PN"
display = ""
for c in secret:
    if c in guessed:
        display = display + c + " "
    else:
        display = display + "_ "
print(display)
```

Έξοδος:

```
P _ _ _ _ N
```

### Κ2 · Το παιχνίδι

```python
# Κρεμάλα
secret = "PYTHON"
guessed = ""
lives = 6
while lives > 0:
    display = ""
    for c in secret:
        if c in guessed:
            display = display + c + " "
        else:
            display = display + "_ "
    print(display + "| Ζωές:", "♥" * lives)
    if "_" not in display:
        print("ΚΕΡΔΙΣΕΣ! 🎉")
        break
    letter = input("Γράμμα: ").upper()
    if letter in guessed:
        print("Το είπες ήδη!")
    elif letter in secret:
        print("Σωστά!")
        guessed = guessed + letter
    else:
        print("Λάθος!")
        lives = lives - 1
else:
    print("ΚΡΕΜΑΣΤΗΚΕΣ! Η λέξη ήταν", secret)
```

Δοκιμαστικές απαντήσεις του Ελέγχου: `a, P, P, y, T, H, O, N`

### Κ3 · ★ Για 2 παίκτες

```python
# Κρεμάλα για 2 παίκτες
secret = input("Παίκτης 1, γράψε μια λέξη: ").upper()
print("\n" * 40)
guessed = ""
lives = 6
while lives > 0:
    display = ""
    for c in secret:
        if c in guessed:
            display = display + c + " "
        else:
            display = display + "_ "
    print(display + "| Ζωές:", "♥" * lives)
    if "_" not in display:
        print("ΚΕΡΔΙΣΕΣ! 🎉")
        break
    letter = input("Γράμμα: ").upper()
    if letter in guessed:
        print("Το είπες ήδη!")
    elif letter in secret:
        print("Σωστά!")
        guessed = guessed + letter
    else:
        print("Λάθος!")
        lives = lives - 1
else:
    print("ΚΡΕΜΑΣΤΗΚΕΣ! Η λέξη ήταν", secret)
```

Δοκιμαστικές απαντήσεις του Ελέγχου: `robot, r, z, o, q, b, x, w, k, j`

## Σπίτι (homework.html)

### Σ1 · Γράμματα σε θέσεις

```python
word = "KEYBOARD"
print(word[2], word[-2])
```

Έξοδος:

```
Y R
```

### Σ2 · Θέση και γράμμα

```python
word = "CAT"
for i in range(len(word)):
    print(i, word[i])
```

Έξοδος:

```
0 C
1 A
2 T
```

### Σ3 · Κόψε στα δύο

```python
code = "PCEP-2027"
print(code[:4])
print(code[5:])
```

Έξοδος:

```
PCEP
2027
```

### Σ4 · Ανάποδα με for

```python
word = "PYTHON"
reverse = ""
for c in word:
    reverse = c + reverse
print(reverse)
```

Έξοδος:

```
NOHTYP
```

### Σ5 · Πόσες λέξεις;

```python
text = "Python is fun to learn"
spaces = 0
for c in text:
    if c == " ":
        spaces = spaces + 1
print("Λέξεις:", spaces + 1)
```

Έξοδος:

```
Λέξεις: 5
```

### Σ6 · Μισό κεφαλαία

```python
text = "hello world"
print(text[:5].upper() + text[5:])
```

Έξοδος:

```
HELLO world
```

### Σ7 · Κρυφό μήνυμα

```python
text = "programming is cool"
secret = ""
for c in text:
    if c in "aeiou":
        secret = secret + "*"
    else:
        secret = secret + c
print(secret)
```

Έξοδος:

```
pr*gr*mm*ng *s c**l
```

### Σ8 · Πόσες φορές το ana;

```python
text = "bananarama"
count = 0
for i in range(len(text) - 2):
    if text[i:i + 3] == "ana":
        count = count + 1
print("Το ana εμφανίζεται", count, "φορές")
```

Έξοδος:

```
Το ana εμφανίζεται 2 φορές
```
