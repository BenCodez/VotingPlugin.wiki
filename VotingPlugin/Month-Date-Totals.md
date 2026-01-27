
## 📘 Example Behavior

| Setting | Behavior |
|----------|-----------|
| **Disabled (default)** | Uses a single `MonthTotal` key, resets each month, overwriting prior data. |
| **Enabled** | Stores month totals in the format `MonthTotal-MONTH-YEAR` and automatically updates `MonthTotal`. |

---

## 🧾 Command

Use `/vote previousmonthtotals`  
→ Lists all previous months with available vote total data.

---

## ⚙️ Configuration Example

```yaml
    ###########################################
    # Month Date Totals
    # Experimental feature
    # Same options apply for proxy servers
    ###########################################

    # Copies MonthTotal into a new format (MonthTotal-MONTH-YEAR)
    # Safe to enable; keeps MonthTotal synced
    StoreMonthTotalsWithDate: false

    # Uses MonthTotal-MONTH-YEAR as the active total tracker
    # Requires StoreMonthTotalsWithDate enabled
    # Early-stage feature; may still have minor bugs
    UseMonthDateTotalsAsPrimaryTotal: false
```

---

## 🔍 Notes

- Enabling `StoreMonthTotalsWithDate` is safe and recommended for networks wanting monthly tracking history.  
- Enabling `UseMonthDateTotalsAsPrimaryTotal` switches **all total tracking** to this new date-based format — only enable this if you understand the implications.  
- Both options support proxy setups and automatically synchronize across servers when `GlobalData` is enabled.

> 🧠 **Tip:** Keep `StoreMonthTotalsWithDate` enabled even if you don’t use the new system yet — it future-proofs your data with no downside.
