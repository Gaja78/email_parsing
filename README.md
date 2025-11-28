"""
Automated Email Loan Parser
"""

import imaplib
import ssl
import re
from email import message_from_bytes
from email.header import decode_header
from bs4 import BeautifulSoup
from datetime import datetime, date
import mysql.connector

# --------------------------------------------------------------------
#                        CONFIGURATION
# --------------------------------------------------------------------
DB_CONFIG = {
    "host": "YOUR_DB_HOST",
    "user": "YOUR_DB_USERNAME",
    "password": "YOUR_DB_PASSWORD",
    "database": "YOUR_DATABASE_NAME"
}

IMAP_HOST = "YOUR_IMAP_HOST"
IMAP_PORT = 993
IMAP_USER = "YOUR_EMAIL_ADDRESS"
IMAP_PASS = "YOUR_EMAIL_PASSWORD"
MAILBOX = "INBOX"

# Only process emails coming from this address (optional)
FROM_FILTER = "EMAIL_TO_FILTER_FROM"

TABLE_NAME = "loan_applications"
BANKS_TABLE_NAME = "banks"


# --------------------------------------------------------------------
#                   BANK MAPPINGS (NEW BANKS ADDED)
# --------------------------------------------------------------------
BANK_LABEL_MAPS = {
    "ALPHA_FINANCE": {
        "application no": "referenceno",
        "customer name": "customer_name",
        "contact no": "contactnumber",
        "branch": "branch_name",
        "loan type": "product",
        "property address": "property_address"
    },
    "BETA_MICRO": {
        "ref number": "referenceno",
        "client": "customer_name",
        "mobile": "contactnumber",
        "area office": "branch_name",
        "loan category": "product"
    },
    "OMEGA_HOME": {
        "case id": "referenceno",
        "borrower name": "customer_name",
        "phone": "contactnumber",
        "region": "branch_name",
        "home address": "property_address"
    },
    "ZENITH_BANK": {
        "ticket no": "referenceno",
        "applicant": "customer_name",
        "contact": "contactnumber",
        "branch name": "branch_name",
        "product code": "product"
    },
    "PRIME_CORP": {
        "lead id": "referenceno",
        "name": "customer_name",
        "contact number": "contactnumber",
        "office": "branch_name",
        "loan plan": "product"
    }
}

# Domain-based detection
BANK_DOMAINS = {
    "ALPHA_FINANCE": ["alpha-fin.com"],
    "BETA_MICRO": ["betamicro.org"],
    "OMEGA_HOME": ["omegahc.net"],
    "ZENITH_BANK": ["zenithmail.com"],
    "PRIME_CORP": ["primecorp.io"]
}

# Subject keyword detection
BANK_SUBJECT_KEYS = {
    "ALPHA_FINANCE": ["alpha", "loan request"],
    "BETA_MICRO": ["beta micro", "loan trigger"],
    "OMEGA_HOME": ["omega", "home credit"],
    "ZENITH_BANK": ["zenith", "ticket"],
    "PRIME_CORP": ["prime", "lead"]
}

# Regex extraction rules
RULES = {
    "ALPHA_FINANCE": {
        "referenceno": r"Application\s*No[:\- ]*([A-Za-z0-9\-\/]{3,30})",
        "customer_name": r"Customer\s*Name[:\- ]*([A-Za-z .]{3,100})",
        "contactnumber": r"([6-9]\d{9})",
        "property_address": r"Address[:\- ]*([\s\S]{6,200})"
    },
    "BETA_MICRO": {
        "referenceno": r"Ref\s*Number[:\- ]*([A-Za-z0-9\-]+)",
        "customer_name": r"Client[:\- ]*([A-Za-z .]{3,100})",
        "contactnumber": r"([6-9]\d{9})"
    },
    "OMEGA_HOME": {
        "referenceno": r"Case\s*ID[:\- ]*([A-Za-z0-9\-]+)",
        "customer_name": r"Borrower\s*Name[:\- ]*([A-Za-z .]{3,100})"
    },
    "ZENITH_BANK": {
        "referenceno": r"Ticket\s*No[:\- ]*([A-Za-z0-9\-]+)",
        "customer_name": r"Applicant[:\- ]*([A-Za-z .]{3,100})"
    },
    "PRIME_CORP": {
        "referenceno": r"Lead\s*ID[:\- ]*([0-9]{3,20})",
        "customer_name": r"Name[:\- ]*([A-Za-z .]{3,100})"
    }
}

# Shortcodes
BANK_SHORTCODE_MAP = {
    "ALPHA_FINANCE": "ALPHA",
    "BETA_MICRO": "BETA",
    "OMEGA_HOME": "OMEGA",
    "ZENITH_BANK": "ZEN",
    "PRIME_CORP": "PRIME"
}


# --------------------------------------------------------------------
#                   HELPER FUNCTIONS
# --------------------------------------------------------------------
def clean_text(val):
    if not val:
        return ""
    v = re.sub(r"<.*?>", " ", str(val))
    v = re.sub(r"\s{2,}", " ", v)
    return v.strip()


def decode_subject(raw):
    if not raw:
        return ""
    parts = decode_header(raw)
    out = ""
    for p, enc in parts:
        if isinstance(p, bytes):
            out += p.decode(enc or "utf-8", errors="ignore")
        else:
            out += str(p)
    return out.strip()


def get_email_body(msg):
    html_parts, text_parts = [], []

    def walk(part):
        if part.is_multipart():
            for sub in part.get_payload():
                walk(sub)
            return

        payload = part.get_payload(decode=True)
        if not payload:
            return

        charset = part.get_content_charset() or "utf-8"
        try:
            content = payload.decode(charset, errors="ignore")
        except:
            return

        if part.get_content_type() == "text/html":
            html_parts.append(content)
        elif part.get_content_type() == "text/plain":
            text_parts.append(content)

    walk(msg)
    return "\n".join(html_parts), "\n".join(text_parts)


def detect_bank(from_header, subject, body_text):
    from_h = (from_header or "").lower()
    subj = (subject or "").lower()
    body = (body_text or "").lower()

    # Domain-based detection
    for bank, domains in BANK_DOMAINS.items():
        for d in domains:
            if d in from_h:
                return bank

    # Subject keywords
    for bank, keys in BANK_SUBJECT_KEYS.items():
        for k in keys:
            if k in subj:
                return bank

    # Body keywords
    for bank, keys in BANK_SUBJECT_KEYS.items():
        for k in keys:
            if k in body:
                return bank

    return None


def parse_html_tables(html):
    out = {}
    if not html:
        return out

    soup = BeautifulSoup(html, "html.parser")
    tables = soup.find_all("table")

    for tbl in tables:
        rows = tbl.find_all("tr")
        for tr in rows:
            cols = tr.find_all(["td", "th"])
            if len(cols) == 2:
                key = clean_text(cols[0].text).lower()
                val = clean_text(cols[1].text)
                out[key] = val

    return out


def extract_from_table(bank_key, table):
    out = {}
    mapping = BANK_LABEL_MAPS.get(bank_key, {})

    for k, v in table.items():
        k_norm = k.strip().lower()
        if k_norm in mapping:
            out[mapping[k_norm]] = v

    return out


def extract_with_regex(bank_key, text, existing):
    out = {}
    rules = RULES.get(bank_key, {})

    for field, pat in rules.items():
        if field in existing:
            continue

        m = re.search(pat, text, re.I)
        if m:
            out[field] = m.group(1).strip()

    return out


def generate_referenceno(conn, bankid, shortcode):
    cur = conn.cursor()
    cur.execute(f"SELECT COUNT(*) FROM {TABLE_NAME} WHERE bankid=%s", (bankid,))
    count = cur.fetchone()[0] or 0
    seq = count + 1

    this_year = date.today().year
    fy = f"{this_year}-{str(this_year+1)[-2:]}"
    return f"{shortcode}/{fy}/{seq:04d}"


def find_bank_row(conn, bank_key):
    shortcode = BANK_SHORTCODE_MAP.get(bank_key)
    cur = conn.cursor()
    cur.execute(f"SELECT bankid, shortcode FROM {BANKS_TABLE_NAME} WHERE shortcode=%s", (shortcode,))
    r = cur.fetchone()
    return r if r else (None, None)


def insert_row(conn, payload):
    cols = ",".join(payload.keys())
    placeholders = ",".join(["%s"] * len(payload))
    sql = f"INSERT INTO {TABLE_NAME} ({cols}) VALUES ({placeholders})"

    cur = conn.cursor()
    try:
        cur.execute(sql, tuple(payload.values()))
        conn.commit()
        return True, cur.lastrowid
    except Exception as e:
        return False, e


# --------------------------------------------------------------------
#                        MAIN ENGINE
# --------------------------------------------------------------------
def main():
    print("Connecting to IMAP server...")

    ctx = ssl._create_unverified_context()
    imap = imaplib.IMAP4_SSL(IMAP_HOST, IMAP_PORT, ssl_context=ctx)
    imap.login(IMAP_USER, IMAP_PASS)
    imap.select(MAILBOX)

    typ, data = imap.search(None, f'FROM "{FROM_FILTER}"')
    ids = data[0].split()
    print("Total messages:", len(ids))

    conn = mysql.connector.connect(**DB_CONFIG)

    for eid in ids:
        typ, msgdata = imap.fetch(eid, "(RFC822)")
        msg = message_from_bytes(msgdata[0][1])

        subject = decode_subject(msg.get("Subject", ""))
        from_email = msg.get("From", "")
        html, text = get_email_body(msg)

        combined = (text or "") + "\n" + (html or "")

        bank = detect_bank(from_email, subject, combined)
        if not bank:
            continue

        table = parse_html_tables(html)
        extracted = extract_from_table(bank, table)

        regex_data = extract_with_regex(bank, combined, extracted)
        extracted.update(regex_data)

        bankid, shortcode = find_bank_row(conn, bank)
        if not bankid:
            print("Bank not found:", bank)
            continue

        refno = generate_referenceno(conn, bankid, shortcode)

        payload = {
            "bankid": bankid,
            "referenceno": refno
        }
        payload.update(extracted)

        ok, res = insert_row(conn, payload)
        if ok:
            print(f"SAVED: {refno}")
        else:
            print("Insert error:", res)

    print("DONE.")


if __name__ == "__main__":
    main()
