# ATPost AI-Powered Development Guide
**Target Implementation Phase:** Sprint Planning & Development
**Last Updated:** 2025-11-24
**BMAD Integration:** Enhanced with MCP servers

## Overview

This guide provides comprehensive instructions for integrating AI into ATPost development workflows using MCP (Model Context Protocol) servers. Designed for 15-repository workspace architecture with Vietnamese market specialization.

## Quick Start

```bash
# Verify MCP setup
cat .claude/mcp-servers.json

# Check workspace health
source claude_code_zai_env.sh
```

## 1. Repository-Specific AI Instructions

### Core Principle
Each repository maintains specialized AI instructions while sharing global ATPost standards.

### Implementation Structure

#### Workspace Level (`/`)
```
ATPost/
├── AI_DEVELOPMENT_GUIDE.md          # This file
├── .ai-context.json                 # Global AI context
├── tools/ai-instructions/           # Template library
│   ├── global-patterns.md          # Cross-repo patterns
│   ├── vietnamese-specific.md       # Vietnamese market rules
│   └── repository-templates/       # Repo-specific templates
└── .claude/mcp-servers.json         # MCP configuration
```

#### Repository Level (Example: `/web/`)
```
web/
├── .ai-instructions.md             # Repository-specific AI rules
├── .ai-context.json               # Repo AI context
├── patterns/                      # Code patterns for AI
│   ├── angular-patterns.md
│   └── vietnamese-ui-patterns.md
└── tests/ai-validation/          # AI output validation
```

### Repository AI Instruction Template

Create `.ai-instructions.md` in each repository:

```markdown
# [Repository Name] AI Development Instructions

## Repository Context
- **Purpose:** [Primary function]
- **Technology Stack:** [List technologies]
- **Dependencies:** [Key dependencies]
- **Integration Points:** [Connections to other repos]

## AI Development Rules

### Code Generation Guidelines
- **Style Guide:** [Specific style requirements]
- **Pattern Compliance:** Must follow patterns in `/patterns/`
- **Vietnamese Requirements:** [Language/cultural specifications]
- **Security Rules:** [Security considerations]

### File Organization Standards
```
src/
├── [standard structure]
├── vietnamese/             # Vietnamese-specific code
└── ai-generated/          # AI-generated components
```

### Testing Requirements
- **Unit Tests:** [Test coverage requirements]
- **Integration Tests:** [Cross-repo testing]
- **Vietnamese Testing:** [Language-specific tests]
- **AI Validation:** [How to validate AI output]

### MCP Integration
- **Context Sources:** [What context to provide]
- **Memory Keys:** [What to store in memory]
- **Search Patterns:** [Code search patterns]

## Common Tasks
1. **Generate Vietnamese Component:** [Specific instructions]
2. **Create API Integration:** [Pattern requirements]
3. **Implement Security Layer:** [Security guidelines]
4. **Add Vietnamese NLP:** [Language processing rules]
```

## 2. MCP-Enhanced Context Management

### Serena Coding Agent Integration

#### Context Sources per Repository

**Web Repository (`/web/`):**
```json
{
  "context_sources": [
    "src/**/*.ts",
    "src/**/*.html",
    "patterns/angular-patterns.md",
    "patterns/vietnamese-ui-patterns.md",
    "../specs/prd.md#web-requirements",
    "../specs/ux-design-specification.md"
  ],
  "search_patterns": [
    "VietnameseComponent",
    "ng-vi-*",
    "*Service.ts"
  ]
}
```

**Mobile Repository (`/mobile/`):**
```json
{
  "context_sources": [
    "lib/**/*.dart",
    "android/**",
    "ios/**",
    "patterns/flutter-patterns.md",
    "patterns/vietnamese-mobile-patterns.md"
  ],
  "search_patterns": [
    "VietnameseWidget",
    "*Screen.dart",
    "*Service.dart"
  ]
}
```

**Services Repositories (`/services/*/`):**
```json
{
  "context_sources": [
    "src/**/*.ts",
    "src/**/*.go",
    "patterns/microservice-patterns.md",
    "patterns/vietnamese-api-patterns.md"
  ],
  "search_patterns": [
    "Vietnamese*",
    "*Controller",
    "*Service",
    "*Repository"
  ]
}
```

### Memory Server Integration

#### Global Knowledge Storage
```bash
# Store project-wide patterns
memory create "architecture" "Multi-repo workspace with Vietnamese specialization"

# Store Vietnamese market requirements
memory create "vietnamese-requirements" "Vietnamese cultural intelligence, language processing, compliance"

# Store technical patterns
memory create "code-patterns" "Angular 18, Flutter 3.19, Node.js + Go hybrid architecture"
```

#### Repository-Specific Memory
```bash
# Web repository patterns
memory create "web-patterns" "Material Design 3.0 with Vietnamese localization"

# Mobile repository patterns
memory create "mobile-patterns" "Flutter cross-platform with Vietnamese optimization"

# Services patterns
memory create "microservice-patterns" "Fastify + REST + gRPC hybrid API design"
```

## 3. AI Code Generation Rules

### Vietnamese Language Processing

#### Code Standards for Vietnamese
```typescript
// Vietnamese Component Naming
export class VietnameseContentProcessor {
  private vietnameseCache = new Map<string, ProcessedVietnamese>();

  // Vietnamese text processing with proper encoding
  processVietnameseText(text: string): ProcessedVietnamese {
    // UTF-8 encoding validation
    // Tone mark normalization
    // Regional dialect handling
  }
}

// Vietnamese API Response Format
interface VietnameseApiResponse<T> {
  success: boolean;
  data: T;
  message: string; // Vietnamese error messages
  vietnamLocalized?: boolean;
}
```

#### Cultural Intelligence Integration
```typescript
// Vietnamese Cultural Context
interface VietnameseCulturalContext {
  region: 'north' | 'central' | 'south';
  formality: 'formal' | 'informal' | 'business';
  culturalElements: string[];
  businessEtiquette: VietnameseBusinessEtiquette;
}
```

### Security & Compliance Rules

#### Vietnamese Cybersecurity Law Compliance
```typescript
// Vietnamese Data Processing
export class VietnameseDataProcessor {
  // Data residency requirements
  async processVietnameseUser(data: VietnameseUserData): Promise<void> {
    // Must process within Vietnam or approved regions
    // Audit logging for compliance
    // Content filtering requirements
  }
}
```

### Performance Optimization for Vietnamese Market

#### Network Optimization
```typescript
// Vietnamese Network Optimization
const VIEETNAM_OPTIMIZATION = {
  cdn: 'cloudfront-vietnam',
  latency: '<200ms',
  compression: 'vietnamese-text-optimized',
  caching: 'aggressive-vietnamese-content'
};
```

## 4. AI-Assisted Testing Strategy

### Test Generation Templates

#### Vietnamese Language Testing
```typescript
// Vietnamese Test Template
describe('Vietnamese Content Processing', () => {
  test('should process Vietnamese text with tone marks', () => {
    const vietnameseText = "Xin chào thế giới";
    const result = processor.processVietnameseText(vietnameseText);
    expect(result.hasToneMarks).toBe(true);
  });

  test('should handle regional dialects', () => {
    const testCases = [
      { region: 'north', text: "Anh ơi" },
      { region: 'south', text: "Anhơi" },
      { region: 'central', text: "Anhơi" }
    ];
    // Test each dialect
  });
});
```

### AI Validation Framework

#### Output Quality Checks
```typescript
// AI Output Validation
interface AIValidationRules {
  vietnameseCompliance: boolean;
  securityStandards: boolean;
  performanceRequirements: boolean;
  codeStyleAdherence: boolean;
  testCoverage: boolean;
}
```

## 5. MCP Server Commands & Workflows

### Essential MCP Commands

#### Serena Coding Agent
```bash
# Find Vietnamese components
find_symbol "Vietnamese*" --type class

# Search for patterns
search_for_pattern "vietnamese.*processing"

# Get symbol overview for context
get_symbols_overview src/components/vietnamese/

# Insert Vietnamese patterns
insert_after_symbol "AppComponent" --content "[Vietnamese routing code]"
```

#### Memory Server
```bash
# Store Vietnamese patterns
write_memory "vietnamese-ui-patterns" "Material Design 3.0 Vietnamese localization patterns"

# Retrieve project context
read_memory "architecture"

# Search for stored knowledge
search_nodes "Vietnamese requirements"
```

### AI Development Workflow Commands

#### Setup Repository for AI Development
```bash
# Initialize AI context
./scripts/setup-ai-context.sh [repository-name]

# Generate code from patterns
./scripts/ai-generate.sh --component [type] --vietnamese

# Validate AI output
./scripts/ai-validate.sh [file-or-directory]
```

## 6. Implementation Checklist

### Phase 1: Foundation Setup
- [ ] Configure MCP servers in `.claude/mcp-servers.json`
- [ ] Create workspace-level AI instructions
- [ ] Set up memory server with Vietnamese knowledge
- [ ] Create AI instruction templates for each repository

### Phase 2: Repository Implementation
- [ ] Create `.ai-instructions.md` for each repository
- [ ] Set up repository-specific context sources
- [ ] Implement Vietnamese language processing patterns
- [ ] Create AI validation test suites

### Phase 3: Workflow Integration
- [ ] Train team on MCP commands
- [ ] Create AI development scripts
- [ ] Set up automated AI output validation
- [ ] Implement continuous learning from AI interactions

## 7. Troubleshooting

### Common Issues

#### MCP Connection Problems
```bash
# Check MCP server status
ps aux | grep mcp

# Restart MCP services
killall mcp-server
claude --restart
```

#### Vietnamese Encoding Issues
```typescript
// UTF-8 validation for Vietnamese text
function validateVietnameseEncoding(text: string): boolean {
  const encoder = new TextEncoder();
  const decoder = new TextDecoder('utf-8', { fatal: true });
  try {
    decoder.decode(encoder.encode(text));
    return true;
  } catch {
    return false;
  }
}
```

## 8. Best Practices

### AI Prompting for Vietnamese Development
1. **Always specify Vietnamese context** in prompts
2. **Include cultural considerations** for content generation
3. **Specify compliance requirements** for Vietnamese regulations
4. **Request performance optimization** for Vietnamese networks
5. **Ask for Vietnamese testing** in generated code

### Memory Management
1. **Store Vietnamese patterns** in memory server
2. **Cache common Vietnamese responses**
3. **Track Vietnamese user preferences**
4. **Maintain cultural context** across sessions

---

## Next Steps

1. **Review this guide** with your development team
2. **Customize templates** for each repository
3. **Set up MCP servers** with this configuration
4. **Test AI workflows** on a small component
5. **Iterate and refine** based on team feedback

**Integration Point:** This guide should be referenced during Sprint Planning workflow and used by Developer Agent during story implementation.

*Generated by BMAD Party Mode - Multi-Agent AI Development Consultation*
*For use with ATPost Vietnamese AI-Powered Social Media Management Platform*