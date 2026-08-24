CREATE USER inv_dba WITH PASSWORD 'inv_dba_passwd';
GRANT ALL PRIVILEGES ON DATABASE invoice_demo TO inv_dba;
GRANT ALL ON SCHEMA public TO inv_dba;