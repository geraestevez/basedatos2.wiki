CREATE TABLE PAISES(id_pais varchar2(4), 
nombre varchar2(100),
 habitantes integer,
 idioma varchar2(40),
 constraint pk_id_pais primary key(id_pais));

insert into paises values('mex','Mexico','900000000','español');
insert into paises values('usa','Estados Unidos','1200000000','ingles');
insert into paises values('jpa','japon','800000000','japones');
insert into paises values('ger','alemania','140000000','aleman');
insert into paises values('bra','brasil','230000000','portugues');

select * from paises;
end;

declare
cursor cur_paises is select * from paises;
total_habitantes integer;
begin
total_habitantes:=0;
for fila in cur_paises loop
total_habitantes:= total_habitantes+fila.habitantes;
dbms_output.put_line('mensajito ' || fila.nombre || 'habitantes' || fila.habitantes);
end loop;
dbms_output.put_line('habitantes de todos los paises: ' || total_habitantes);
end;