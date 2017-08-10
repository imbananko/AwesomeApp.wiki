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