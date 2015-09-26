CREATE DATABASE flashcardapp_db;

CREATE USER 'flashcarduser'@'localhost' IDENTIFIED BY 'flashcard';

GRANT ALL PRIVILEGES ON flashcardapp_db.* TO 'flashcarduser'@'%' WITH GRANT OPTION;

FLUSH PRIVILEGES;