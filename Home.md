Welcome to the MachOne wiki!
Python 3.10.6 (tags/v3.10.6:9c7b4bd, Aug  1 2022, 21:53:49) [MSC v.1932 64 bit (AMD64)] on win32
Type "help", "copyright", "credits" or "license()" for more information.
#pygame import
import pygame
#import der Random Funktion die Zufallszahlen generiert
import random

# Initialisierung von Pygame
pygame.init()

# Bildschirmgröße
WIDTH, HEIGHT = 1920, 1080


# Farben
BLACK = (0, 0, 0)
GREEN = (0, 255, 0)

# Anzahl der Spalten und Zeilen
COLUMNS = 80
ROWS = 60

# Größe der Zellen
CELL_SIZE = 10

# Geschwindigkeit, mit der die Matrix aktualisiert wird (in Millisekunden)
UPDATE_SPEED = 50

# Erstellen des Bildschirms
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Matrix Screensaver")

# Funktion zum Zeichnen des Textes
def draw_text(text, x, y, size):
    font = pygame.font.SysFont("monospace", size)
    text_surface = font.render(text, True, GREEN)
    screen.blit(text_surface, (x, y))

# Funktion zum Zufälligen Generieren von Zeichen
def random_char():
    return chr(random.randint(33, 126))

# Hauptfunktion zum Ausführen des Bildschirmschoners
def matrix_screensaver():
    matrix = [['' for _ in range(COLUMNS)] for _ in range(ROWS)]
    row_counters = [0] * COLUMNS
    
    running = True
    clock = pygame.time.Clock()
    
    while running:
        screen.fill(BLACK)
        
        # Zufällige Buchstaben in die Matrix einfügen
        for i in range(COLUMNS):
            if row_counters[i] == 0 or random.random() < 0.1:
                matrix[row_counters[i]][i] = random_char()
            row_counters[i] = (row_counters[i] + 1) % ROWS
        
        # Matrix zeichnen
        for y in range(ROWS):
            for x in range(COLUMNS):
                draw_text(matrix[y][x], x * CELL_SIZE, y * CELL_SIZE, CELL_SIZE)
        
        # Events verarbeiten
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                running = False
        
        pygame.display.flip()
        clock.tick(UPDATE_SPEED)

# Bildschirmschoner ausführen
matrix_screensaver()

# Pygame beenden
pygame.quit()

SyntaxError: multiple statements found while compiling a single statement
import pygame
import random

# Initialisierung von Pygame
pygame.init()

# Bildschirmgröße
WIDTH, HEIGHT = 800, 600

# Farben
BLACK = (0, 0, 0)
GREEN = (0, 255, 0)

# Anzahl der Spalten und Zeilen
COLUMNS = 80
ROWS = 60

# Größe der Zellen
CELL_SIZE = 10

# Geschwindigkeit, mit der die Matrix aktualisiert wird (in Millisekunden)
UPDATE_SPEED = 50

# Erstellen des Bildschirms
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Matrix Screensaver")

# Funktion zum Zeichnen des Textes
def draw_text(text, x, y, size):
    font = pygame.font.SysFont("monospace", size)
    text_surface = font.render(text, True, GREEN)
    screen.blit(text_surface, (x, y))

# Funktion zum Zufälligen Generieren von Zeichen
def random_char():
    return chr(random.randint(33, 126))

# Hauptfunktion zum Ausführen des Bildschirmschoners
def matrix_screensaver():
    matrix = [['' for _ in range(COLUMNS)] for _ in range(ROWS)]
    row_counters = [0] * COLUMNS

    running = True
    clock = pygame.time.Clock()

    while running:
        screen.fill(BLACK)

        # Zufällige Buchstaben in die Matrix einfügen
        for i in range(COLUMNS):
            if row_counters[i] == 0 or random.random() < 0.1:
                matrix[row_counters[i]][i] = random_char()
            row_counters[i] = (row_counters[i] + 1) % ROWS

        # Matrix zeichnen
        for y in range(ROWS):
            for x in range(COLUMNS):
                draw_text(matrix[y][x], x * CELL_SIZE, y * CELL_SIZE, CELL_SIZE)

        # Events verarbeiten
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                running = False

        pygame.display.flip()
        clock.tick(UPDATE_SPEED)

# Bildschirmschoner ausführen
matrix_screensaver()

# Pygame beenden
pygame.quit()# one_piece_coin.py

import hashlib

class OnePieceCoinHash:
    def __init__(self, size=100):
        self.size = size
        self.hash_table = [None] * size

    def _hash_function(self, data):
        return int(hashlib.md5(data.encode()).hexdigest(), 16) % self.size

    def insert(self, data):
        index = self._hash_function(data)
        if self.hash_table[index] is None:
            self.hash_table[index] = data
        else:
            # Handle collision using linear probing
            while self.hash_table[index] is not None:
                index = (index + 1) % self.size
            self.hash_table[index] = data

    def search(self, data):
        index = self._hash_function(data)
        if self.hash_table[index] == data:
            return index
        else:
            # Handle collision using linear probing
            original_index = index
            while self.hash_table[index] != data:
                index = (index + 1) % self.size
                if index == original_index:
                    return None
            return index

    def display_table(self):
        print("OnePieceCoin Hash Table:")
        for i, data in enumerate(self.hash_table):
            if data is not None:
                print(f"Index {i}: {data}")
            else:
                print(f"Index {i}: None")


if __name__ == "__main__":
    # Test the OnePieceCoinHash class
    hash_table = OnePieceCoinHash(size=10)
    hash_table.insert("Alice")
    hash_table.insert("Bob")
    hash_table.insert("Charlie")
    hash_table.insert("Dave")
    hash_table.insert("Eve")

    hash_table.display_table()

    # Search for a data
    search_key = "Charlie"
    index = hash_table.search(search_key)
    if index is not None:
        print(f"{search_key} found at index {index}")
    else:
        print(f"{search_key} not found in the hash table.")

SyntaxError: multiple statements found while compiling a single statement
