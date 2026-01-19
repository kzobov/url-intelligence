# URL Intelligence Pipeline

A structured data enrichment, categorization, and prioritization system for analyzing collections of URLs.

## Overview

This tool transforms raw URL lists into actionable intelligence reports. It's designed to help you:

- **Organize** scattered bookmarks and saved links
- **Prioritize** learning resources by value
- **Discover** themes and patterns across your collected content
- **Plan** structured learning paths from disorganized materials

## Features

- 🔍 **URL Preprocessing** - Normalize and extract metadata from URLs
- 🧠 **Content Intelligence** - Infer titles, descriptions, topics, and entity tags
- 📊 **Topic Clustering** - Group URLs by semantic similarity
- ⭐ **Priority Scoring** - Rank by learning and utility value (1-5 scale)
- 📋 **Multiple Outputs** - Sorted tables, cluster maps, tag reports, learning roadmaps

## Project Structure

```
url-intelligence/
├── README.md                    # This file
├── skills/
│   └── url-intelligence/
│       ├── SKILL.md            # Skill metadata and description
│       ├── PROMPT.md           # System prompt for the pipeline
│       └── examples/
│           └── sample_input.txt # Example input format
├── url_analysis_output.md       # Generated analysis report
├── url_analysis_sorted.csv      # CSV export of results
└── learning_roadmap.md          # Curated learning path
```

## Usage

### As an AI Skill

The `skills/url-intelligence/` directory contains a skill-wrapped version that can be integrated into AI agent systems:

1. **SKILL.md** - Metadata, triggers, and capability description
2. **PROMPT.md** - Complete system prompt for execution

### Direct Usage

Provide a list of URLs (one per line, CSV, or JSON) and the pipeline will:

1. Preprocess and normalize URLs
2. Extract/infer content metadata
3. Cluster by topic
4. Score priority (1=highest, 5=lowest)
5. Generate sorted outputs

## Priority Scoring Guide

| Score | Level | Criteria |
|-------|-------|----------|
| 1 | Essential | Foundational courses, core docs, comprehensive curricula |
| 2 | High Value | Advanced tutorials, important frameworks, quality repos |
| 3 | Medium-High | Research papers, product announcements, useful tools |
| 4 | Medium | General tutorials, specific docs, reference materials |
| 5 | Lower | Ephemeral content, shopping, search queries |

## Output Formats

### 1. Sorted Table (CSV)
Complete data with all extracted fields, sorted by priority.

### 2. Cluster Map
Themed groupings with descriptions and representative content.

### 3. Tag Frequency Report
Most common subjects, tools, companies, and people mentioned.

### 4. Learning Roadmap
Phased learning path with time estimates and rationale.

## Example Analysis

From a collection of ~500 URLs:

- **16** Priority 1 (Essential) resources identified
- **42** Priority 2 (High Value) resources
- **8** Major topic clusters discovered
- **150-hour** learning roadmap generated

## Contributing

Feel free to extend the pipeline:

- Add new content type classifiers
- Improve priority scoring heuristics
- Add output format options
- Enhance cluster detection algorithms

## License

MIT License - Use freely for personal and commercial projects.
