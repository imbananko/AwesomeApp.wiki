    ALTER TABLE `db_grad_cs_1917`.`login_trail` 
    DROP FOREIGN KEY `login_trail_ibfk_1`,
    DROP FOREIGN KEY `login_trail_ibfk_2`;
    ALTER TABLE `db_grad_cs_1917`.`login_trail` 
    CHANGE COLUMN `logged_in_user_id` `logged_in_user_id` CHAR(40) NULL ,
    CHANGE COLUMN `logged_in_auser_id` `logged_in_auser_id` CHAR(40) NULL ;
    ALTER TABLE `db_grad_cs_1917`.`login_trail` 
    ADD CONSTRAINT `login_trail_ibfk_1`
        FOREIGN KEY (`logged_in_user_id`)
        REFERENCES `db_grad_cs_1917`.`users` (`user_id`),
    ADD CONSTRAINT `login_trail_ibfk_2`
        FOREIGN KEY (`logged_in_auser_id`)
        REFERENCES `db_grad_cs_1917`.`anonymous_users` (`anonymous_user_id`);
***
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
***
    CREATE PROCEDURE `getAverageBetween`(IN dateFrom NVARCHAR(30), IN dateTo NVARCHAR(30))
    BEGIN

        -- SELECT UNIX_TIMESTAMP(dateFrom), UNIX_TIMESTAMP(dateTo);
        SELECT i.instrument_name as 'instrumentName', subBuy.averageBuy, subSell.averageSell FROM instrument i
        LEFT JOIN (
            SELECT d.deal_instrument_id, AVG(d.deal_amount * d.deal_quantity) AS averageBuy FROM deal d
            WHERE d.deal_type = 'B' AND UNIX_TIMESTAMP(d.deal_time) BETWEEN UNIX_TIMESTAMP(dateFrom) AND UNIX_TIMESTAMP(dateTo)
            GROUP BY deal_instrument_id) subBuy ON i.instrument_id = subBuy.deal_instrument_id
        LEFT JOIN (
            SELECT d.deal_instrument_id, AVG(d.deal_amount * d.deal_quantity) AS averageSell FROM deal d
            WHERE d.deal_type = 'S' AND UNIX_TIMESTAMP(d.deal_time) BETWEEN UNIX_TIMESTAMP(dateFrom) AND UNIX_TIMESTAMP(dateTo)
            GROUP BY deal_instrument_id) subSell ON i.instrument_id = subSell.deal_instrument_id;
  
    END
***
    CREATE PROCEDURE `getTradesQuantityById`(IN counterPartyId INT(11))
    BEGIN
        SET SESSION group_concat_max_len = 1000000;

        SELECT CONCAT('SELECT ',
            GROUP_CONCAT(
                    CONCAT(
                        "MAX(IF(`instrument_name` = '", data.instrument_name, '\',trades_count,NULL)) AS `',
                            instrument_name, '`')),' 
                        FROM (SELECT
                        i.instrument_name,
                        SUM(d.deal_quantity) AS `trades_count`
                        FROM deal d
                            LEFT JOIN instrument i ON d.deal_instrument_id = i.instrument_id
                            WHERE d.deal_counterparty_id = ', counterPartyId,
                            ' GROUP BY d.deal_counterparty_id, d.deal_instrument_id
                            ORDER BY i.instrument_name) as tableFrom')
                        INTO @SQL
                        FROM
                            (SELECT
                            i.instrument_name,
                            SUM(d.deal_quantity) AS 'trades_count'
                            FROM deal d
                            LEFT JOIN instrument i ON d.deal_instrument_id = i.instrument_id
                            WHERE d.deal_counterparty_id = counterPartyId
                            GROUP BY d.deal_counterparty_id, d.deal_instrument_id) AS data;

                            -- SELECT @SQL; -- see the query only for debug

                            PREPARE stmt FROM @SQL;
                            EXECUTE stmt;
                            DEALLOCATE PREPARE stmt;
    
    END