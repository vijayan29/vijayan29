"""Fetch LeetCode solved counts and rewrite the block between the README markers."""
import json
import os
import re
import urllib.request
from datetime import datetime, timezone

USERNAME = os.environ.get("LEETCODE_USERNAME", "VIJAYAN_G")
START = "<!-- LEETCODE_SOLVED_START -->"
END = "<!-- LEETCODE_SOLVED_END -->"

QUERY = """
query userStats($username: String!) {
  allQuestionsCount { difficulty count }
  matchedUser(username: $username) {
    submitStatsGlobal { acSubmissionNum { difficulty count } }
  }
}
"""


def fetch():
    payload = json.dumps({"query": QUERY, "variables": {"username": USERNAME}}).encode()
    req = urllib.request.Request(
        "https://leetcode.com/graphql",
        data=payload,
        headers={
            "Content-Type": "application/json",
            "Referer": f"https://leetcode.com/u/{USERNAME}/",
            "User-Agent": "Mozilla/5.0 (profile-readme-updater)",
        },
    )
    with urllib.request.urlopen(req, timeout=30) as r:
        return json.load(r)["data"]


def main():
    data = fetch()
    solved = {d["difficulty"]: d["count"] for d in data["matchedUser"]["submitStatsGlobal"]["acSubmissionNum"]}
    total = {d["difficulty"]: d["count"] for d in data["allQuestionsCount"]}

    block = (
        f"{START}\n"
        f"**Solved: {solved['All']} / {total['All']} problems** "
        f"(Easy: {solved['Easy']} | Medium: {solved['Medium']} | Hard: {solved['Hard']})\n\n"
        f"<sub>Last synced: {datetime.now(timezone.utc).strftime('%d %b %Y, %H:%M UTC')}</sub>\n"
        f"{END}"
    )

    with open("README.md", encoding="utf-8") as f:
        readme = f.read()

    new = re.sub(rf"{re.escape(START)}.*?{re.escape(END)}", block, readme, flags=re.S)
    if new != readme:
        with open("README.md", "w", encoding="utf-8") as f:
            f.write(new)
        print("README updated")
    else:
        print("No change")


if __name__ == "__main__":
    main()
