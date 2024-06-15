# RentHub
## This is a microservices application

* ### Database code for Sign Up Api
`create schema Renthub;
create table Renthub.user (
user_id int auto_increment NOT NULL primary key,
username varchar(50)  NOT NULL UNIQUE,
email_id varchar(100) NOT NULL UNIQUE,
password_hash char(60) NOT NULL,
created_at TIMESTAMP DEFAULT current_timestamp,
updated_at timestamp DEFAULT current_timestamp on update current_timestamp,
INDEX idx_username (username),
index idx_email(email_id))ENGINE=InnoDB;
`
