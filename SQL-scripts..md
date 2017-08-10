    CREATE FUNCTION `getToken`(userName VARCHAR(40)) RETURNS int(11)
    BEGIN
	DECLARE token INT(11);
    
        SET token = (
        SELECT login_id
        FROM db_grad_cs_1917.login_trail
        WHERE logged_in_user_id = userName
        OR logged_in_auser_id = userName);

    RETURN token;
    END

***
    CREATE FUNCTION `generateToken`() RETURNS int(11)
    BEGIN
	DECLARE token INT(11);
        SET token = ROUND( RAND() * (999999999 - 100000000) + 100000000 );
    
        WHILE ( EXISTS( SELECT login_id FROM login_trail WHERE login_id = token) ) DO
		SET @token := ROUND( RAND() * (999999999 - 100000000) + 100000000 );
        END WHILE;
    
    RETURN token;
    END