import streamlit as st
import pandas as pd
import formulas
import re

st.set_page_config(page_title="FinCode | LeetCode for Finance", layout="wide")

# --- 1. Drill Definition ---
DRILL = {
    "title": "Free Cash Flow & DSCR Sizing",
    "track": "Corporate Banking & Credit",
    "difficulty": "Easy",
    "prompt": (
        "A middle-market borrower generates **$15.0M** in EBITDA. Cash taxes are **$3.2M**, "
        "maintenance CapEx is **$1.8M**, mandatory debt amortization is **$2.5M**, and cash "
        "interest expense is **$1.5M**.\n\n"
        "Using Excel formulas (starting with `=`), calculate:\n"
        "1. **CFADS** (Cell `B5`)\n"
        "2. **Total Debt Service** (Cell `B8`)\n"
        "3. **DSCR** (Cell `B9`)"
    ),
    "hint": "CFADS = `=B2-B3-B4` | Total Debt Service = `=B6+B7` | DSCR = `=B5/B8`",
    # Row index 1..9 mirrors Excel rows (Row 1 is header in Excel coordinates)
    "rows": [
        {"Row": 2, "Line Item ($M)": "EBITDA", "Amount": "15.0", "Notes": "LTM Adjusted EBITDA", "Editable": False},
        {"Row": 3, "Line Item ($M)": "Less: Cash Taxes", "Amount": "3.2", "Notes": "Cash tax outflow", "Editable": False},
        {"Row": 4, "Line Item ($M)": "Less: Maintenance CapEx", "Amount": "1.8", "Notes": "Ongoing capex", "Editable": False},
        {"Row": 5, "Line Item ($M)": "CFADS", "Amount": "", "Notes": "Target Cell B5", "Editable": True},
        {"Row": 6, "Line Item ($M)": "Mandatory Amortization", "Amount": "2.5", "Notes": "Scheduled principal", "Editable": False},
        {"Row": 7, "Line Item ($M)": "Cash Interest Expense", "Amount": "1.5", "Notes": "Senior debt interest", "Editable": False},
        {"Row": 8, "Line Item ($M)": "Total Debt Service", "Amount": "", "Notes": "Target Cell B8", "Editable": True},
        {"Row": 9, "Line Item ($M)": "DSCR (x)", "Amount": "", "Notes": "Target Cell B9", "Editable": True},
    ],
    "rules": [
        {"label": "CFADS (Cell B5)", "row": 5, "expected": 10.0, "tol": 0.01, "require_formula": True},
        {"label": "Total Debt Service (Cell B8)", "row": 8, "expected": 4.0, "tol": 0.01, "require_formula": True},
        {"label": "DSCR Ratio (Cell B9)", "row": 9, "expected": 2.5, "tol": 0.01, "require_formula": True},
    ],
}

# --- 2. Excel Formula Evaluator ---
def evaluate_sheet(df: pd.DataFrame) -> dict[int, float | str]:
    """Evaluates Excel-style cell references (B2..B9) in dependency order."""
    raw_map = {}
    for _, r in df.iterrows():
        raw_map[int(r["Row"])] = str(r["Amount"]).strip()

    resolved: dict[int, float | str] = {}

    def resolve_row(row_num: int, visited: set[int]) -> float | str:
        if row_num in resolved:
            return resolved[row_num]
        if row_num in visited:
            return "#CYCLE!"
        visited.add(row_num)

        expr = raw_map.get(row_num, "")
        if expr == "":
            return ""

        # Plain numeric input
        if not expr.startswith("="):
            try:
                val = float(expr)
                resolved[row_num] = val
                return val
            except ValueError:
                return "#VALUE!"

        # Replace B<row> references with resolved numbers
        def replace_ref(match: re.Match) -> str:
            ref_row = int(match.group(1))
            ref_val = resolve_row(ref_row, visited.copy())
            if not isinstance(ref_val, (int, float)):
                raise ValueError(f"Invalid ref B{ref_row}")
            return str(ref_val)

        try:
            substituted = re.sub(r"\bB(\d+)\b", replace_ref, expr.upper())
            # Use the `formulas` parser to evaluate standard Excel syntax safely
            func = formulas.Parser().ast(substituted)[1].compile()
            result = float(func())
            resolved[row_num] = result
            return result
        except Exception:
            return "#ERROR!"

    for r_num in raw_map:
        resolve_row(r_num, set())

    return resolved


# --- 3. UI Layout ---
left_col, right_col = st.columns([5, 7], gap="large")

with left_col:
    st.caption(f"{DRILL['difficulty']}  •  {DRILL['track']}")
    st.title(DRILL["title"])
    st.markdown(DRILL["prompt"])

    st.info(
        "**Grid Reference Guide**\n"
        "- Column **B** holds all numeric inputs and target formulas.\n"
        "- Enter formulas directly in the **Amount (Col B)** column for rows **5, 8, and 9** (e.g., `=B2-B3-B4`)."
    )

    with st.expander("Need a Formula Hint?"):
        st.markdown(DRILL["hint"])

with right_col:
    st.subheader("Interactive Model (Column B = Amount)")

    base_df = pd.DataFrame(DRILL["rows"])

    edited_df = st.data_editor(
        base_df[["Row", "Line Item ($M)", "Amount", "Notes"]],
        column_config={
            "Row": st.column_config.NumberColumn("Excel Row", disabled=True, width="small"),
            "Line Item ($M)": st.column_config.TextColumn("Line Item (Col A)", disabled=True),
            "Amount": st.column_config.TextColumn(
                "Amount (Col B)",
                help="Type an Excel formula starting with '=' in rows 5, 8, and 9",
            ),
            "Notes": st.column_config.TextColumn("Notes (Col C)", disabled=True),
        },
        hide_index=True,
        use_container_width=True,
        key="model_grid",
    )

    # Live preview of evaluated numbers
    evaluated = evaluate_sheet(edited_df)
    preview_df = edited_df[["Row", "Line Item ($M)"]].copy()
    preview_df["Calculated Value"] = preview_df["Row"].map(
        lambda r: f"{evaluated[r]:.2f}" if isinstance(evaluated.get(r), float) else evaluated.get(r, "—")
    )

    with st.expander("Live Calculated Values", expanded=True):
        st.dataframe(preview_df, hide_index=True, use_container_width=True)

    if st.button("Run & Grade Model", type="primary", use_container_width=True):
        all_passed = True
        st.markdown("### Test Results")

        for rule in DRILL["rules"]:
            r_num = rule["row"]
            raw_entry = str(edited_df.loc[edited_df["Row"] == r_num, "Amount"].values[0]).strip()
            calc_val = evaluated.get(r_num)

            if not isinstance(calc_val, float):
                all_passed = False
                st.error(f"❌ **{rule['label']}**: Empty or invalid formula (`{raw_entry or 'blank'}`).")
            elif abs(calc_val - rule["expected"]) > rule["tol"]:
                all_passed = False
                st.error(
                    f"❌ **{rule['label']}**: Expected `{rule['expected']:.2f}`, got `{calc_val:.2f}`."
                )
            elif rule["require_formula"] and not raw_entry.startswith("="):
                all_passed = False
                st.warning(
                    f"⚠️ **{rule['label']}**: Value `{calc_val:.2f}` is right, but hardcoded. Use a `=` formula."
                )
            else:
                st.success(f"✅ **{rule['label']}**: Passed (`{raw_entry}`) → `{calc_val:.2f}`")

        if all_passed:
            st.balloons()
