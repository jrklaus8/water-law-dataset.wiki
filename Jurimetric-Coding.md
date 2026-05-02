# Jurimetric Coding

The dataset includes seven jurimetric variables coded via the `jurimetric_coding.py` engine using regex pattern matching across Portuguese, English, Dutch, and French.

---

## Variables

### 1. `hr_language` — Human Rights / Right-to-Water Framing

**Definition:** Whether the decision invokes a human rights or right-to-water framing — i.e., treats water access as a fundamental right rather than a commercial service dispute.

**Coded from:** Case summary (`inhoudsindicatie` / `ementa`) only — to avoid false positives from procedural metadata.

**Results:**
| Country | HR Language | % |
|---------|-------------|---|
| Brazil | 226 / 11,724 | 1.9% |
| Canada | 0 / 3,218 | 0.0% |
| Netherlands | 0 / 18,569 | 0.0% |

---

### 2. `sust_language` — Sustainability Framing

**Definition:** Whether the decision invokes sustainability, environmental protection, or intergenerational equity language.

**Results:** 193 cases (0.6% of total), almost exclusively Brazilian.

---

### 3. `governance_cat` — Governance Category

**Definition:** The primary dispute type in the case.

| Category | Description | Count | % |
|----------|-------------|-------|---|
| `tariff_dispute` | Billing/tariff challenge | 5,634 | 16.8% |
| `connection_refusal` | Utility refused connection | 1,163 | 3.5% |
| `sanitation_sewage` | Sewage/sanitation infrastructure | 305 | 0.9% |
| `regulatory_permit` | Licensing/permit dispute | 185 | 0.6% |
| `informal_settlement` | Irregular/informal settlement | 96 | 0.3% |
| `irrigation_agricultural` | Agricultural water use | 83 | 0.2% |
| `riparian_waterway` | Waterway/river rights | 79 | 0.2% |
| `hydroelectric_dam` | Dam/hydroelectric dispute | 72 | 0.2% |
| `water_quality` | Contamination/quality | 66 | 0.2% |
| `flooding` | Flooding/drainage | 62 | 0.2% |
| `groundwater` | Groundwater/wells | 20 | 0.1% |
| `other_water` | Other water-related | 25,746 | 76.8% |

---

### 4. `win_loss` — Litigation Outcome *(Brazil only)*

**Definition:** Whether the household/user or the utility won the case.

| Outcome | Count |
|---------|-------|
| `user_wins` | 629 |
| `utility_wins` | 1,476 |
| `mixed` | 511 |
| `unclear` | 9,108 |

> Note: High "unclear" count reflects TJDFT's Elasticsearch output, which often lacks outcome language in the summary field.

---

### 5. `mp_involvement` — Ministério Público *(Brazil only)*

**Definition:** Whether the case involves the Ministério Público acting as a public interest litigant.

**Result:** 427 cases (3.6% of Brazilian cases).

---

### 6. `indigenous_water` — Indigenous/First Nations Water Rights

**Definition:** Whether the case involves Indigenous or First Nations water rights.

**Result:** 1 case (Canada, as expected).

---

### 7. `public_interest` — Collective/Public Interest Framing

**Definition:** Whether the case is framed as a collective action or public interest matter (class action, diffuse rights, etc.).

**Result:** 1,616 cases (4.8% of total).

---

## Coding Engine

The coding engine (`utils/jurimetric_coding.py`) uses:

- **Text scope:** HR/sust patterns applied to summary only; governance patterns applied to all text fields
- **Language coverage:** Portuguese (`[aáàâã]gua`, `abastecimento`, etc.), English (`water supply`, `right to water`), Dutch (`waterlevering`, `drinkwater`), French (`eau`, `fourniture`)
- **Pattern count:** ~120 regex patterns across all 7 variables
- **False positive control:** The HR/sust variables were restricted to summary-only text after early tests found 98%+ false positive rates from `legal_area = "Direito à Água / Saneamento"`

See the [source code](https://github.com/jrklaus8/water-law-dataset/blob/main/utils/jurimetric_coding.py) for all patterns.
