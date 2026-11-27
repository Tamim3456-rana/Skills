# Skills
Knowledgeable
from pathlib import Path
import argparse
import zipfile
import re
import sys
import io


def find_skill_files(zip_path: Path):
    if not zip_path.is_file():
        raise FileNotFoundError(f"ZIP file not found: {zip_path}")

    with zipfile.ZipFile(zip_path) as archive:
        return [
            name for name in archive.namelist()
            if name.endswith("/SKILL.md") and not name.endswith("/templates/SKILL.md")
        ]


def read_skill(archive: zipfile.ZipFile, path: str):
    return archive.read(path).decode("utf-8", errors="replace")


def extract_title(markdown: str, fallback: str):
    for line in markdown.splitlines():
        line = line.strip()
        if line.startswith("# "):
            return line.removeprefix("# ").strip()

    return fallback.replace("-", " ").title()


def skill_name(path: str):
    parts = [part for part in path.split("/") if part]
    try:
        return parts[-2]
    except IndexError:
        return Path(path).stem


def search_skills(zip_path: Path, query: str = "", limit: int = 100):
    results = []

    with zipfile.ZipFile(zip_path) as archive:
        for path in find_skill_files(zip_path):
            markdown = read_skill(archive, path)
            name = skill_name(path)
            title = extract_title(markdown, name)

            searchable = f"{name}\n{title}\n{markdown}".lower()
            if query.lower() in searchable:
                results.append({
                    "name": name,
                    "title": title,
                    "path": path,
                    "description": markdown_excerpt(markdown),
                })

    return results[:limit]


def markdown_excerpt(markdown: str, length: int = 180):
    lines = []

    for line in markdown.splitlines():
        line = re.sub(r"^#{1,6}\s+", "", line.strip())
        line = re.sub(r"[`*_>\[\]()]", "", line).strip()

        if line and not line.startswith("---"):
            lines.append(line)

        if sum(map(len, lines)) >= length:
            break

    text

