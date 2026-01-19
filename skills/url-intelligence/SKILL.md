# URL Intelligence Pipeline Skill

## Skill Metadata

```yaml
name: url-intelligence-pipeline
version: 1.0.0
description: Analyze, categorize, cluster, and prioritize URLs for learning and utility value
author: AI Assistant
tags:
  - url-analysis
  - content-intelligence
  - learning-resources
  - prioritization
  - clustering
triggers:
  - analyze urls
  - categorize links
  - prioritize resources
  - url intelligence
  - link analysis
```

## Description

This skill transforms a raw list of URLs into a structured intelligence report. It extracts metadata, clusters content by topic, scores priority based on learning/utility value, and generates actionable outputs including sorted tables, cluster maps, and learning roadmaps.

## When to Use

Use this skill when:
- You have a collection of bookmarks or saved links to organize
- You need to prioritize learning resources
- You want to understand the themes/topics across a set of URLs
- You need to clean up and categorize research materials
- You want to create a structured learning path from scattered resources

## Input

The skill accepts:
- A file containing URLs (one per line, CSV, or JSON)
- A list of URLs provided directly
- Mixed content files where URLs need to be extracted

## Output

The skill produces:

### 1. Sorted Table
A comprehensive table with columns:
- Cluster, Priority Score, Priority Rationale, Content Type, Domain, Title, Meta Description, Detailed Topic Summary, Entity Tags, URL, Platform Type

### 2. Cluster Map
Grouped themes with:
- Cluster descriptions
- Representative links
- Common entities
- Topic coverage

### 3. Tag Frequency Report
Top recurring:
- Subjects
- Tools/Frameworks
- Companies/Organizations
- People

### 4. Learning Roadmap
Prioritized sequence of highest-value items to learn first.

## Pipeline Phases

### Phase 1: URL Preprocessing
- Normalize URLs (strip UTM params, fragments)
- Extract Domain, Path, Filename, Platform Type

### Phase 2: Content Intelligence
- Extract/infer Page Title, Meta Description
- Identify Main Topic and generate Detailed Summary
- Tag entities (subjects, organizations, people)
- Classify Content Type

### Phase 3: Topic Clustering
- Group URLs by semantic similarity
- Generate cluster names and descriptions
- Identify representative links per cluster

### Phase 4: Priority Scoring (1-5, 1=highest)

**Learning Value Factors:**
- Depth of content
- Uniqueness of knowledge
- Longevity (evergreen vs ephemeral)
- Technical rigor

**Utility Value Factors:**
- Practical applicability
- Reusability (code, frameworks, APIs)
- Actionability
- Educational value

### Phase 5: Sorted Output
Results sorted by:
1. Priority Score ASC
2. Cluster
3. Title

### Phase 6: Deliverables Generation
Generate all output formats (table, cluster map, tag report, roadmap)

### Phase 7: File Handling
- Auto-detect URL columns in multi-column files
- Merge multiple input files
- Deduplicate before processing

## Example Usage

```
User: Analyze these URLs and help me prioritize what to learn first:
[paste URLs or attach file]