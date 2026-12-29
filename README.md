2. Reproduce the issue before changing anything
Run this independent test in Snowflake. It does not access or modify your business tables.
EXECUTE IMMEDIATE $$
BEGIN
    FOR rec IN (
        SELECT
            'DEMO_TASK' AS task_name,
            'DEMO_QUERY' AS query_id
    ) DO
        RETURN rec.task_name;
    END FOR;

    RETURN 'NO ROWS';
END;
$$;


Expected result: A compilation error reproducing the unsupported inline multi-column subquery behavior.

This will establish direct evidence independently of the telemetry framework.
3. Actual code change
Procedure: DEV_DATA_TELEMETRY.TASK_MONITOR.SP_ORCHESTRATE_CENTRALIZED_TELEMETRY

Location: Immediately after the following statement:
SELECT COUNT(*) INTO :V_VIRTUOUS_SUCCESS_EVENTS
FROM TMP_VIRTUOUS_SUCCESS_EVENTS;


Original code
Replace this section
  IF (V_VIRTUOUS_SUCCESS_EVENTS > 0) THEN
    FOR rec IN (
      SELECT task_name, query_id
      FROM TMP_VIRTUOUS_SUCCESS_EVENTS
      ORDER BY completed_time, scheduled_time,
               task_name, attempt_number
    ) DO
      LET V_REC_TASK_NAME VARCHAR;
      LET V_REC_TASK_RUN_ID VARCHAR;
      SELECT E.TASK_NAME, E.TASK_RUN_ID
        INTO :V_REC_TASK_NAME, :V_REC_TASK_RUN_ID
      FROM DEV_DATA_TELEMETRY.TASK_MONITOR.TASK_EXECUTION_HISTORY E
      WHERE E.SNOWFLAKE_QUERY_ID = rec.query_id
        AND UPPER(E.DATABASE_NAME) = ''DEV_LANDING''
        AND UPPER(E.SCHEMA_NAME) = ''VIRTUOUS''
        AND UPPER(E.TASK_NAME) = UPPER(rec.task_name);


Replace with this code
Proposed corrected section
  IF (V_VIRTUOUS_SUCCESS_EVENTS > 0) THEN

    LET C_VIRTUOUS_SUCCESS_EVENTS CURSOR FOR
      SELECT task_name, query_id
      FROM TMP_VIRTUOUS_SUCCESS_EVENTS
      ORDER BY completed_time, scheduled_time,
               task_name, attempt_number;

    FOR rec IN C_VIRTUOUS_SUCCESS_EVENTS DO

      LET V_REC_LOOKUP_TASK_NAME VARCHAR := rec.task_name;
      LET V_REC_QUERY_ID VARCHAR := rec.query_id;
      LET V_REC_TASK_NAME VARCHAR;
      LET V_REC_TASK_RUN_ID VARCHAR;

      SELECT E.TASK_NAME, E.TASK_RUN_ID
        INTO :V_REC_TASK_NAME, :V_REC_TASK_RUN_ID
      FROM DEV_DATA_TELEMETRY.TASK_MONITOR.TASK_EXECUTION_HISTORY E
      WHERE E.SNOWFLAKE_QUERY_ID = :V_REC_QUERY_ID
        AND UPPER(E.DATABASE_NAME) = ''DEV_LANDING''
        AND UPPER(E.SCHEMA_NAME) = ''VIRTUOUS''
        AND UPPER(E.TASK_NAME) = UPPER(:V_REC_LOOKUP_TASK_NAME);


Keep everything from the subsequent CALL SP_COLLECT_TASK_TELEMETRY statement onward unchanged.
4. Why these changes are required
Original	Replacement	Reason
FOR rec IN (SELECT ...)	Declared cursor	Avoids unsupported scalar subquery
rec.query_id inside SQL	:V_REC_QUERY_ID	Proper SQL variable binding
rec.task_name inside SQL	:V_REC_LOOKUP_TASK_NAME	Proper SQL variable binding
The cursor does not need an explicit OPEN or CLOSE when used in a FOR loop. Snowflake also documents using a colon prefix when binding scripting variables inside SQL statements. 
Snowflake Documentation+1

5. Validate the replacement independently
Before deploying the actual procedure, execute this standalone test:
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
