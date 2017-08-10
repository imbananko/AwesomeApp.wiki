    CREATE FUNCTION `getToken`(userName VARCHAR(40)) 
    RETURNS int(11)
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
    CREATE FUNCTION `generateToken`() 
    RETURNS int(11)
    BEGIN
	DECLARE token INT(11);
        SET token = ROUND( RAND() * (999999999 - 100000000) + 100000000 );
    
        WHILE ( EXISTS( SELECT login_id FROM login_trail WHERE login_id = token) ) DO
		SET @token := ROUND( RAND() * (999999999 - 100000000) + 100000000 );
        END WHILE;
    
    RETURN token;
    END
***
    CREATE FUNCTION `tryToLogin`(userName VARCHAR(40), userPassword VARCHAR(20)) 
    RETURNS varchar(100)
    BEGIN
        DECLARE foundUser VARCHAR(40);
        DECLARE foundPassword VARCHAR(20);
        DECLARE userToken INT(11);
	
        SELECT user_id, user_pwd
        INTO foundUser, foundPassword
        FROM users 
        WHERE user_id = userName;
    
        IF (foundUser IS NULL) THEN
            RETURN 'FOUND USER IS NULL';
        END IF;
    
        IF (foundPassword != userPassword) THEN
            RETURN 'FOUND PASSWORD DOES NOT MATCH';
        END IF;
    
        SET userToken = getToken(userName);
    
        IF (userToken IS NULL) THEN
            SET userToken = generateToken();
        
            INSERT INTO login_trail
            VALUES (userToken, userName, null, NOW());
        ELSE
	
        UPDATE login_trail 
        SET login_date_and_time = NOW()
        WHERE login_id = userToken;
        END IF;
    
        RETURN 'CAN BE LOGIN';
    END
