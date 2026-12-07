# File-handling
Automation tool


import os
from datetime import datetime


def scan_text_files(folder_path):
  if not os.path.exists(folder_path):
    return f"Folder '{folder_path}' nahi mila."

  report_lines = []
  report_lines.append(f"Automation Report - {datetime.now()}")
  report_lines.append("-" * 40)

  files_found = 0

  for filename in sorted(os.listdir(folder_path)):
    if filename.endswith(".txt"):
      files_found += 1
      full_path = os.path.join(folder_path, filename)

      with open(full_path, "r", encoding="utf-8", errors="ignore") as f:
        content = f.read()

      lines_count = len(content.splitlines())
      words_count = len(content.split())

      report_lines.append(f"File: {filename}")
      report_lines.append(f"  Lines: {lines_count} | Words: {words_count}")

  if files_found == 0:
    report_lines.append("Koi .txt file nahi mili.")

  return "\n".join(report_lines)


if __name__ == "__main__":
  target_folder = "notes_input"
  os.makedirs(target_folder, exist_ok=True)

  result = scan_text_files(target_folder)
  print(result)

  with open("summary_report.txt", "w", encoding="utf-8") as out:
    out.write(result)
