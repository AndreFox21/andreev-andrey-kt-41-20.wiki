Add information to database:



insert into "AcademGroups" (group_name, group_description)
select 'KT-41-20', 'Не удалена';

insert into "AcademGroups" (group_name, group_description)
select 'KT-42-20', 'Не удалена';

insert into "AcademGroups" (group_name, group_description)
select 'KT-41-18', 'Удалена';

insert into "db_Students" (student_name, academ_group_id, student_description)
select 'Иванов И.В.', 1,'';

insert into "db_Students" (student_name, academ_group_id, student_description)
select 'Николаев А.А.', 1,'Отчислен';

insert into "db_Students" (student_name, academ_group_id, student_description)
select 'Давыдов Н.Н.', 1,'';

insert into "db_Students" (student_name, academ_group_id, student_description)
select 'Петров Г.Д.', 2,'';

insert into "db_Students" (student_name, academ_group_id, student_description)
select 'Иванов Е.Е.', 2,'';

insert into "db_Students" (student_name, academ_group_id, student_description)
select 'Сидоров С.К.', 3,'';
