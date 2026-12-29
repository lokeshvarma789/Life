EXECUTE IMMEDIATE $$
DECLARE
    V_TEST_RESULT VARCHAR;
BEGIN
    LET C_TEST CURSOR FOR
        SELECT
            'DEMO_TASK' AS task_name,
            'DEMO_QUERY' AS query_id;

    FOR rec IN C_TEST DO

        LET V_TASK_NAME VARCHAR := rec.task_name;
        LET V_QUERY_ID VARCHAR := rec.query_id;

        SELECT :V_TASK_NAME || ' | ' || :V_QUERY_ID
        INTO :V_TEST_RESULT;

    END FOR;

    RETURN V_TEST_RESULT;
END;
$$;
