Welcome to the Ejercicio_Implementacion wiki!

Link del modelo de clases realizado en GenmyModel: https://app.genmymodel.com/api/projects/_SYR-0PpJEe2JlLbgf0QSMg/diagrams/_SYR-0_pJEe2JlLbgf0QSMg/svg

# Glosario de términos

- Se tiene la clase Persona la cual es la clase padre de Director y Persona.
- La clase Serie tiene una relación de tipo ASOCIACION BIDIRECCIONAL con la clase Actor, en esta su multiplicidad es la siguiente: Un Actor pueda estar vinculado a 1 o mas series, y una serie tiene 1 o mas actores.

- La clase Serie tiene una relación de tipo COMPOSICION con la clase Director, ya que, bajo la lógica establecida se tiene que solo UN Director se asocia a una Serie, y una serie no puede vivir si no tiene por lo menos un Director. Un Director esta asociado a 1 o mas series.

- Existe una clase Categoria la cual tiene una relación de tipo ASOCIACION BIDIRECCIONAL con la clase Serie, donde su multiplicidad es la siguiente: Una Categoria esta asociada a 1 o mas series, y una serie tiene 1 o mas categorías.

- Existe una clase Episodio la cual tiene una relación de tipo COMPOSICION con la clase Serie, esta relación se da ya que un Episodio no puede existir sin una serie, y una serie no puede existir sin episodios. La multiplicidad es que una Serie tiene muchos episodios, y un Episodio solo pertenece a una Serie.

- La clase Plataforma tiene una relación de tipo AGREGACION con la clase Plan dado que, una Plataforma tiene entre 1 o mas planes, y la clase Plan solo le pertenece a una Plataforma, y estas clases pueden vivir independiente dado que cabe la posibilidad que existan plataformas que no tengan planes.

- Por ultimo la clase Plataforma tiene una relación de tipo ASOCIACION BIDIRECCIONAL con la clase Serie, la multiplicidad es la siguiente, una Serie esta en muchas plataformas, y una Plataforma tiene muchas series.