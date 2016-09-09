CREATE DATABASE flashcardapp_db;

CREATE USER 'flashcarduser'@'localhost' IDENTIFIED BY 'flashcard';

GRANT ALL ON flashcardapp_db.* TO 'flashcarduser'@'localhost';

FLUSH PRIVILEGES;