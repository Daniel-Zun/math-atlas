# Math Atlas

A personal knowledge site for organizing mathematics for the graduate entrance examination by topic. Start with a concept and record your understanding, problem clues, and different solution methods.

[中文](README.md)

## Features

Create your own categories and record topics, thoughts, problem clues, and solution methods. Search or filter by category, and edit or delete notes.

Markdown and mathematical expressions written as `$...$` are supported. The page loads Marked and MathJax from jsDelivr; if those dependencies are unavailable, it falls back to plain text.

## Getting started

Download `math-atlas.html` and open it locally in a modern browser; no build is required. Fill in a category, topic, and notes, then select “保存知识点” (Save knowledge point). Use the search box or category buttons to find notes, and select “编辑” (Edit) to change one.

## Data and backups

Notes are stored in the current browser's local storage and are separated by browser and page origin. Clearing browser data may erase notes; changing browsers or page origins will not automatically carry them over.

Use “导出备份” (Export backup) and “导入备份” (Import backup) at the bottom of the page to save and restore JSON. Export the current notes before importing a backup.

`math-atlas-backup.json` in this repository is a one-time snapshot containing a function-limit example. It does not update automatically as local notes change. The repository is public, so anyone can view its files.

## Files

`math-atlas.html` is the single-file front end; `math-atlas-backup.json` is an exported snapshot of notes.
