```mermaid
classDiagram
direction BT
class Compagny {
   text Compagny_name
   text Postal_adress
   text Mail_adress
   text Activity_sector
   integer ID_sector
   integer ID_compagny
}
class Owner {
   integer ID_person
   text ID_role
}
class Person {
   text First_name
   text Last_name
   text Mail_adress
   text Password
   integer ID_compagny
   integer ID_person
}
class Question {
   text Title_question
   integer ID_theme
   integer ID_question
}
class Questionnaire {
   integer ID_questionnaire
}
class Reply {
   integer Note
   integer ID_person
   integer ID_questionnaire
   integer ID_question
}
class Role {
   text Role_name
   text Acces
   text ID_role
}
class Sector {
   text Sector_name
   integer ID_sector
}
class Theme {
   text Theme_name
   integer ID_theme
}
class _prisma_migrations {
   varchar(64) checksum
   timestamp with time zone finished_at
   varchar(255) migration_name
   text logs
   timestamp with time zone rolled_back_at
   timestamp with time zone started_at
   integer applied_steps_count
   varchar(36) id
}

Compagny  -->  Sector : ID_sector
Owner  -->  Person : ID_person
Owner  -->  Role : ID_role
Person  -->  Compagny : ID_compagny
Question  -->  Theme : ID_theme
Reply  -->  Person : ID_person
Reply  -->  Question : ID_question
Reply  -->  Questionnaire : ID_questionnaire

```