# Contributing to n8n Claude Code Plugin

Thank you for your interest in contributing!

## How to Contribute

### Reporting Issues

1. Check existing issues first
2. Include clear reproduction steps
3. Include your Claude Code version
4. Include relevant error messages

### Pull Requests

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes
4. Test with Claude Code
5. Submit PR with clear description

### Code Style

- **Markdown**: Follow existing formatting patterns
- **JSON**: Use 2-space indentation
- **Documentation**: Be concise and clear

### Adding Commands

Commands go in `commands/` directory:
- Use clear, action-oriented names
- Document all parameters
- Include examples
- Define output format

### Adding Skills

Skills reference the upstream [n8n-skills](https://github.com/czlonkowski/n8n-skills) repository.

For new skills, consider contributing to the upstream project first.

### Adding Agents

Agents go in `agents/` directory:
- Follow the numbered naming convention (00-09)
- Define clear responsibilities
- Document state management
- Include error handling

### Adding Edge Cases

Edge cases go in `edge-cases/` directory:
- Use ID format: `[CATEGORY]-[NUMBER]`
- Include problem description
- Include correct solution
- Include common mistakes

## Testing

Test your changes with:
1. Build a simple workflow
2. Validate an existing workflow
3. Debug a known error
4. Deploy to a test instance

## Questions?

Open an issue with the "question" label.

---

## License

By contributing, you agree that your contributions will be licensed under the MIT License.
