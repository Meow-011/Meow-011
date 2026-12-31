name: Commit stats

# Reads Meow-011's public repositories and updates the commit-stats and workshop
# sections of README.md, between their markers. Needs no extra tokens or accounts.

on:
  schedule:
    - cron: "17 20 * * 0" # Mondays at 03:17 Bangkok time
  workflow_dispatch:

permissions:
  contents: write

jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - name: Update README.md
        env:
          GH_TOKEN: ${{ github.token }}
          GH_USER: ${{ github.repository_owner }}
        run: |
          python3 - <<'PY'
          import json, os, re, sys, urllib.error, urllib.request
          from datetime import datetime, timedelta, timezone

          API = os.environ.get("GITHUB_API_URL", "https://api.github.com")
          USER = os.environ["GH_USER"]
          BANGKOK = timezone(timedelta(hours=7))

          def get(path):
              request = urllib.request.Request(
                  API + path,
                  headers={"Authorization": f"Bearer {os.environ['GH_TOKEN']}",
                           "Accept": "application/vnd.github+json"})
              with urllib.request.urlopen(request, timeout=30) as response:
                  return json.load(response)

          def pages(path):
              page = 1
              while True:
                  try:
                      items = get(f"{path}&per_page=100&page={page}")
                  except urllib.error.HTTPError as error:
                      if error.code == 409:  # an empty repository
                          return
                      raise
                  yield from items
                  if len(items) < 100:
                      return
                  page += 1

          hours, days, languages, releases = [0] * 4, [0] * 7, {}, []
          for repo in pages(f"/users/{USER}/repos?type=owner"):
              if repo["private"] or repo["fork"] or repo["name"].lower() == USER.lower():
                  continue
              for language, size in get(f"/repos/{repo['full_name']}/languages").items():
                  languages[language] = languages.get(language, 0) + size
              for release in get(f"/repos/{repo['full_name']}/releases?per_page=10"):
                  if release["published_at"] and not release["draft"]:
                      releases.append((release["published_at"], repo["name"], release["tag_name"]))
              for item in pages(f"/repos/{repo['full_name']}/commits?author={USER}"):
                  when = datetime.fromisoformat(
                      item["commit"]["author"]["date"].replace("Z", "+00:00")).astimezone(BANGKOK)
                  hours[when.hour // 6] += 1
                  days[when.weekday()] += 1

          total = sum(days)
          if not total:
              sys.exit("No commits found, so README.md was left alone.")

          def rows(names, counts):
              return "\n".join(
                  f"{name}{count:>5}  {'█' * round(count / total * 14):░<14}{count / total:>7.1%}"
                  for name, count in zip(names, counts))

          hours = hours[1:] + hours[:1]  # start the day at 06:00
          owl = sum(hours[2:]) > sum(hours[:2])
          title = "I'm a night owl 🦉" if owl else "I'm an early bird 🐤"
          names = ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"]
          best = names[days.index(max(days))]
          times = rows(["🌞 Morning  ", "🌆 Daytime  ", "🌃 Evening  ", "🌙 Night    "], hours)
          week = rows([f"{name:<11}" for name in names], days)

          section = f"""<table align="center">
          <tr>
          <td valign="top">

          **{title}**

          ```text
          {times}
          ```

          </td>
          <td valign="top">

          **📅 Most productive on {best}**

          ```text
          {week}
          ```

          </td>
          </tr>
          </table>

          <p align="center"><sub>{total:,} commits in public repositories · Bangkok time</sub></p>"""

          code = sum(languages.values())
          top = sorted(languages.items(), key=lambda item: -item[1])[:5]
          spoken = "\n".join(
              f"{name[:12]:<13}{'█' * round(size / code * 18):░<18}{size / code:>7.1%}"
              for name, size in top)
          shipped = "\n".join(
              f"{name[:14]:<15}{tag[:10]:<11}"
              f"{datetime.fromisoformat(when.replace('Z', '+00:00')).astimezone(BANGKOK):%d %b %Y}"
              for when, name, tag in sorted(releases, reverse=True)[:5])
          workshop = f"""
          **💬 Languages I build with**

          ```text
          {spoken or "Nothing here yet"}
          ```

          **🚀 Recently shipped**

          ```text
          {shipped or "Nothing here yet"}
          ```
          """

          text = open("README.md", encoding="utf-8").read()
          for marker, content in [("commit-stats", section), ("workshop", workshop)]:
              text, found = re.subn(
                  rf"(<!-- {marker}:start -->\n).*?(\n<!-- {marker}:end -->)",
                  lambda match: match[1] + content + match[2], text, flags=re.S)
              if found != 1:
                  sys.exit(f"README.md needs one pair of {marker} markers.")
          open("README.md", "w", encoding="utf-8").write(text)
          PY

      - name: Save the change
        run: |
          git diff --quiet -- README.md && exit 0
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git commit -m "Update commit stats" -- README.md
          git push
