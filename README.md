-- =====================================================================================
-- SCTASK0194688 / RITM0137547 - Vantage Annuity: impact analysis for LG009, AF110, AG001, AV146
-- Profiling queries: prove with DATA (not just code reading) whether Vantage is in scope,
-- and whether Ingenium (ING) logic would silently drop the new Vantage plans.
--
-- Written in DB2 syntax because the reports run "SQL DB2" pass-through.
-- Replace <SCHEMA> with the value KCENVR sets for &SCHEMA in the environment you test in.
-- READ-ONLY. Confirm column names in the data dictionary where marked (confirm).
-- Sections: 1-3 LG009 | 4 AF110 report 1 | 5 double count | 6 AF110 Rising Star | 7 AV146 | 8 AG001
-- Keep every result (screenshot or export) - it is the evidence behind the impact analysis.
-- =====================================================================================


-- 1. TODAY: how much Vantage (L70 plans 980 / 981) flows through LG009 tab 5 ("Annuities")?
--    First see exactly how the plan codes are stored (padding / suffixes).
SELECT PLAN_ID, COUNT(*) AS POLICIES
FROM <SCHEMA>.T8LPOL
WHERE CRNT_REC_IND = 'Y'
  AND PLAN_ID LIKE '98%'
GROUP BY PLAN_ID
ORDER BY PLAN_ID;

--    Applications signed in the last 12 months, by plan, using LG009 tab 5 logic
--    (T8LPOL + T8LCVGA, current records). If 980 / 981 show up here, LG009 is IN SCOPE today.
SELECT P.PLAN_ID,
       COUNT(DISTINCT P.POL_ID)            AS APPS_SIGNED_12M,
       MIN(P.POL_APP_SIGN_DT)              AS FIRST_SIGN_DT,
       MAX(P.POL_APP_SIGN_DT)              AS LAST_SIGN_DT
FROM <SCHEMA>.T8LPOL P
JOIN <SCHEMA>.T8LCVGA C
  ON C.CO_ID = P.CO_ID AND C.POL_ID = P.POL_ID AND C.CRNT_REC_IND = 'Y'
WHERE P.CRNT_REC_IND = 'Y'
  AND P.POL_APP_SIGN_DT >= CURRENT DATE - 12 MONTHS
GROUP BY P.PLAN_ID
ORDER BY APPS_SIGNED_12M DESC;


-- 2. HOW ING CLASSIFIES PRODUCTS TODAY: the codes the requirement asks about.
--    Shows every plan with its insurance type, plan insurance type and business class,
--    so each report filter can be checked against the values the 16 new Vantage plans will carry.
--    (confirm) column names: POL_INS_TYP_CD, POL_BUS_CLAS_CD on T8POL; PLAN_INS_TYP_CD on TPD.
SELECT P.CO_ID,
       P.PLAN_ID,
       P.POL_INS_TYP_CD,
       P.POL_BUS_CLAS_CD,
       D.PLAN_INS_TYP_CD,
       COUNT(DISTINCT P.POL_ID) AS POLICIES
FROM <SCHEMA>.T8POL P
LEFT JOIN <SCHEMA>.TPD D
  ON D.CO_ID = P.CO_ID AND D.PLAN_ID = P.PLAN_ID
WHERE P.CRNT_REC_IND = 'Y'
GROUP BY P.CO_ID, P.PLAN_ID, P.POL_INS_TYP_CD, P.POL_BUS_CLAS_CD, D.PLAN_INS_TYP_CD
ORDER BY P.POL_INS_TYP_CD, P.PLAN_ID;


-- 3. HIDDEN EXCLUSIONS ("join attrition") - LG009 tabs 1-4 have NO plan / type filter,
--    but every INNER JOIN can still drop a product whose data looks different (annuities often
--    have no annual premium row, different agent linkage, or another company code).
--    Run for the 16 new Vantage plan codes once they exist in test (INT / PMO).
--    Every column should equal TOTAL_POLICIES; a smaller number = that join drops Vantage.
SELECT P.CO_ID,
       COUNT(DISTINCT P.POL_ID)                                                     AS TOTAL_POLICIES,
       COUNT(DISTINCT CASE WHEN P.CO_ID IN ('01', '50')    THEN P.POL_ID END)       AS PASS_CO_ID_FILTER,
       COUNT(DISTINCT CASE WHEN L.POL_ID IS NOT NULL       THEN P.POL_ID END)       AS HAS_T8PLP,
       COUNT(DISTINCT CASE WHEN B.POL_FCT_ID IS NOT NULL   THEN P.POL_ID END)       AS HAS_T9APB,
       COUNT(DISTINCT CASE WHEN G.AGT_CNTRCT_ID IS NOT NULL THEN P.POL_ID END)      AS HAS_T9AGC,
       COUNT(DISTINCT CASE WHEN AW.AGT_DEMO_ID IS NOT NULL THEN P.POL_ID END)       AS HAS_AGENT_T9WF2,
       COUNT(DISTINCT CASE WHEN GW.AGT_ID IS NOT NULL      THEN P.POL_ID END)       AS HAS_GA_T9WF2,
       COUNT(DISTINCT CASE WHEN P.POL_APP_RECV_DT IS NOT NULL THEN P.POL_ID END)    AS HAS_APP_RECV_DT
FROM <SCHEMA>.T8POL P
LEFT JOIN <SCHEMA>.T8PLP L
  ON L.CO_ID = P.CO_ID AND L.POL_ID = P.POL_ID AND L.CRNT_REC_IND = 'Y'
LEFT JOIN <SCHEMA>.T9APB B
  ON B.POL_FCT_ID = P.POL_FCT_ID AND B.CRNT_REC_IND = 'Y'
LEFT JOIN <SCHEMA>.T9AGC G
  ON G.AGT_CNTRCT_ID = B.AGT_CNTRCT_ID AND G.CRNT_REC_IND = 'Y'
LEFT JOIN <SCHEMA>.T9WF2 AW
  ON AW.AGT_DEMO_ID = G.AGT_DEMO_ID AND AW.CRNT_REC_IND = 'Y'
LEFT JOIN <SCHEMA>.T9WF2 GW
  ON GW.AGT_ID = G.GA_AGT_ID AND GW.CRNT_REC_IND = 'Y'
WHERE P.CRNT_REC_IND = 'Y'
  AND P.PLAN_ID IN ('<NEW_VANTAGE_PLAN_1>', '<NEW_VANTAGE_PLAN_2>')       -- the 16 new ING plan codes
GROUP BY P.CO_ID;


-- 4. AF110 (Rising Star / NAFIC): annuity credit comes from agent aggregate tables, not from a
--    plan filter. Check that annuity credits exist today and who builds them (DataMart / ELT question).
SELECT C.AGT_PERF_YR,
       SUM(C.ANTY_APP_CR_QTY) AS ANNUITY_APP_CREDITS,
       SUM(C.ALL_GRS_CR_QTY)  AS ALL_GROSS_CREDITS
FROM <SCHEMA>.T8ALX C
WHERE C.CRNT_REC_IND = 'Y'
  AND C.CO_ID IN ('01', '50')
GROUP BY C.AGT_PERF_YR
ORDER BY C.AGT_PERF_YR DESC
FETCH FIRST 3 ROWS ONLY;


-- 5. DOUBLE-COUNT GUARD (only if in-force L70 Vantage policies are CONVERTED to ING):
--    the same policy number in both systems would be counted twice by LG009 (tab 4 + tab 5)
--    and by AF110 (ING count + L70 annuity count).
SELECT COUNT(*) AS POLICIES_IN_BOTH_SYSTEMS
FROM <SCHEMA>.T8LPOL L
JOIN <SCHEMA>.T8POL P
  ON P.POL_ID = L.POL_ID AND P.CRNT_REC_IND = 'Y'
WHERE L.CRNT_REC_IND = 'Y'
  AND L.PLAN_ID IN ('980', '981');


-- =====================================================================================
-- 6. AF110 RISING STAR (report 2) - will ING Vantage keep counting?
--    Today Vantage counts through SQL2PARTB (L70 annuity new issue -> L70_APOL_COUNT), and
--    NEW_L_A_APPS = ING_POL_COUNT + L70_LPOL_COUNT + L70_APOL_COUNT feeds "50 New Life Applications".
--    After the move it can only count through SQL2H1 (ING_POL_COUNT), which has NO product filter,
--    only: TMVTX.MVT_TRXN_LN_NUM IN ('060','070','085') AND TPD.PLAN_SUPP_BNFT_CD IN ('N',' ').
--    So the deciding question is: do ANNUITY issues on Ingenium create movement lines 060/070/085?
--    If a date comparison fails with SQLCODE -401/-180, the column is CHAR: swap
--    "CURRENT DATE - 12 MONTHS" for a literal such as '2025-12-01'.
-- =====================================================================================

-- 6a. Proof from TODAY's data (no need to wait for Vantage test policies):
--     which movement lines do ING base coverages produce, by business class?
--     If the annuity business class shows rows on 060/070/085 -> ING annuities are already counted
--     by AF110 and Vantage will be too (Option A: test only).
--     If the annuity class never appears on those lines -> Vantage would silently drop out (Option B).
SELECT P.POL_BUS_CLAS_CD,
       M.MVT_TRXN_LN_NUM,
       COUNT(DISTINCT M.POL_ID)  AS POLICIES,
       SUM(M.MVT_TRXN_POL_QTY)   AS POL_QTY
FROM <SCHEMA>.TMVTX M
JOIN <SCHEMA>.TPD D
  ON D.CO_ID = M.CO_ID AND D.PLAN_ID = M.CVG_PLAN_ID
 AND D.PLAN_SUPP_BNFT_CD IN ('N', ' ')
JOIN <SCHEMA>.T8POL P
  ON P.CO_ID = M.CO_ID AND P.POL_ID = M.POL_ID AND P.CRNT_REC_IND = 'Y'
WHERE M.MVT_TRXN_PRCES_DT >= CURRENT DATE - 12 MONTHS
GROUP BY P.POL_BUS_CLAS_CD, M.MVT_TRXN_LN_NUM
ORDER BY P.POL_BUS_CLAS_CD, M.MVT_TRXN_LN_NUM
WITH UR;

-- 6b. Plan setup for the 16 new Vantage plans (run in INT / PMO once the plans are configured).
--     PLAN_SUPP_BNFT_CD must be 'N' or ' ' on the base plans or SQL2H1 drops them.
--     T9PH_ROW = 'MISSING' means AV146-style joins to the plan header would drop the plan too.
SELECT D.CO_ID,
       D.PLAN_ID,
       D.PLAN_SUPP_BNFT_CD,
       CASE WHEN H.PLAN_ID IS NULL THEN 'MISSING' ELSE 'OK' END AS T9PH_ROW
FROM <SCHEMA>.TPD D
LEFT JOIN <SCHEMA>.T9PH H
  ON H.CO_ID = D.CO_ID AND H.PLAN_ID = D.PLAN_ID AND H.CRNT_REC_IND = 'Y'
WHERE D.PLAN_ID IN ('<NEW_VANTAGE_PLAN_1>', '<NEW_VANTAGE_PLAN_2>')       -- the 16 new ING plan codes
ORDER BY D.CO_ID, D.PLAN_ID
WITH UR;

-- 6c. Movement lines actually produced by the Vantage TEST policies (after issue + the movement batch).
--     Expected for Option A: each base plan shows line 060 (or 070 / 085) at issue.
SELECT M.CO_ID,
       M.CVG_PLAN_ID,
       M.MVT_TRXN_LN_NUM,
       COUNT(DISTINCT M.POL_ID)  AS POLICIES,
       MIN(M.MVT_TRXN_PRCES_DT)  AS FIRST_PRCES_DT,
       MAX(M.MVT_TRXN_PRCES_DT)  AS LAST_PRCES_DT
FROM <SCHEMA>.TMVTX M
WHERE M.CVG_PLAN_ID IN ('<NEW_VANTAGE_PLAN_1>', '<NEW_VANTAGE_PLAN_2>')
GROUP BY M.CO_ID, M.CVG_PLAN_ID, M.MVT_TRXN_LN_NUM
ORDER BY M.CO_ID, M.CVG_PLAN_ID, M.MVT_TRXN_LN_NUM
WITH UR;

-- 6d. V_CVGA source values. SQL2H1 filters CVGA.SOURCE = 'INGENIUM' but SQL2PARTB (L70 annuity)
--     has NO source filter: if converted policies keep the same CO_ID / POL_ID / CVG_NUM,
--     the L70 count would also match the Ingenium agent rows (double count).
SELECT SOURCE, COUNT(*) AS ROWS_IN_VIEW
FROM <SCHEMA>.V_CVGA
GROUP BY SOURCE
WITH UR;

-- 6e. Credit basis change. L70 annuity count gives EACH writing agent a full count;
--     the ING count gives SUM(CVG_AGT_SHR_PCT/100), i.e. 0.5 + 0.5 on a split case, and
--     NEW_L_A_APPS is an I8 field, so fractions are dropped. How many recent Vantage sales are split?
SELECT X.AGENTS_ON_POLICY, COUNT(*) AS POLICIES
FROM (
      SELECT P.CO_ID, P.POL_ID, COUNT(DISTINCT A.AGT_ID) AS AGENTS_ON_POLICY
      FROM <SCHEMA>.T8LPOL P
      JOIN <SCHEMA>.T8LCVG C
        ON C.CO_ID = P.CO_ID AND C.POL_ID = P.POL_ID AND C.CRNT_REC_IND = 'Y'
      JOIN <SCHEMA>.V_CVGA A
        ON A.CO_ID = C.CO_ID AND A.POL_ID = C.POL_ID AND A.CVG_NUM = C.CVG_NUM
      WHERE P.CRNT_REC_IND = 'Y'
        AND P.PLAN_ID IN ('980', '981')
        AND P.POL_ISS_EFF_DT >= CURRENT DATE - 12 MONTHS
      GROUP BY P.CO_ID, P.POL_ID
     ) X
GROUP BY X.AGENTS_ON_POLICY
ORDER BY X.AGENTS_ON_POLICY
WITH UR;


-- =====================================================================================
-- 7. AV146 QUARTERLY US PAYOUT ANNUITIES (Actuarial)
--    Reads ACTUARIAL.IA_VALU (schema HARDCODED, loaded manually by Actuarial each month) joined to
--    T8POL and T9PH, limited to 14 hardcoded PAYOUT plan codes (SPIA IA*, settlement tables TA/TB/TC*,
--    USIPR). A deferred annuity is outside this report unless it annuitises into a payout plan.
-- =====================================================================================

-- 7a. What does Actuarial's manual load contain at the latest snapshot? If only payout plans appear
--     (and never 980 / 981), Vantage is outside AV146's universe today.
SELECT A.SNAP_SHOT_DT,
       A.PLAN_ID,
       A.INS_TYP,
       A.IA_QUOT_TYP_CD,
       COUNT(*) AS ROWS_LOADED
FROM ACTUARIAL.IA_VALU A
WHERE A.CRNT_REC_IND = 'Y'
  AND A.SNAP_SHOT_DT = (SELECT MAX(B.SNAP_SHOT_DT) FROM ACTUARIAL.IA_VALU B)
GROUP BY A.SNAP_SHOT_DT, A.PLAN_ID, A.INS_TYP, A.IA_QUOT_TYP_CD
ORDER BY A.PLAN_ID
WITH UR;

-- 7b. Freshness of the manual load (the report filters SNAP_SHOT_DT = &END_DATE; a missed load
--     gives an EMPTY quarter, not an error).
SELECT SNAP_SHOT_DT, COUNT(*) AS ROWS_LOADED
FROM ACTUARIAL.IA_VALU
GROUP BY SNAP_SHOT_DT
ORDER BY SNAP_SHOT_DT DESC
FETCH FIRST 6 ROWS ONLY
WITH UR;

-- 7c. Does IA_VALU exist in the TEST database? The schema is hardcoded (not &SCHEMA), so test runs may
--     read production valuation rows or fail. Run the line that matches your DB2 platform.
SELECT TABSCHEMA, TABNAME, CARD, STATS_TIME FROM SYSCAT.TABLES WHERE TABNAME = 'IA_VALU';        -- DB2 LUW
SELECT CREATOR, NAME, CARDF, STATSTIME     FROM SYSIBM.SYSTABLES WHERE NAME = 'IA_VALU';         -- DB2 z/OS

-- 7d. Can the hardcoded Q / NQ list be replaced by the policy's own pension qualification code
--     (already selected by the report)? Equivalent only if every 'NQ' row has one code
--     (expected 'N') and no 'Q' row has it. Run before proposing the change, keep the output as evidence.
SELECT A.PLAN_ID,
       CASE WHEN A.PLAN_ID IN ('TACNQU', 'TBLNQU', 'TCJNQU', 'IACNQU', 'IAJNQU', 'IALNQU', 'USIPR')
            THEN 'NQ' ELSE 'Q' END AS Q_NQ_AS_REPORTED_TODAY,
       T.POL_PNSN_QUALF_CD,
       COUNT(*) AS POLICIES
FROM ACTUARIAL.IA_VALU A
JOIN <SCHEMA>.T8POL T
  ON T.CO_ID = A.CO_ID AND T.POL_ID = A.POL_ID AND T.CRNT_REC_IND = 'Y'
WHERE A.CRNT_REC_IND = 'Y'
  AND A.CO_ID = '01'
  AND A.SNAP_SHOT_DT = (SELECT MAX(B.SNAP_SHOT_DT) FROM ACTUARIAL.IA_VALU B)
GROUP BY A.PLAN_ID, T.POL_PNSN_QUALF_CD
ORDER BY A.PLAN_ID, T.POL_PNSN_QUALF_CD
WITH UR;


-- =====================================================================================
-- 8. AG001 - pending (file not yet received). Same checklist: explicit filters (PLAN_ID lists,
--    INS_TYP, BUS_CLAS, CO_ID, transaction / line codes), implicit filters (INNER JOINs,
--    CRNT_REC_IND, date fields, WHERE / DEFINE after HOLD, MATCH merge phrases), and -INCLUDEs.
-- =====================================================================================
