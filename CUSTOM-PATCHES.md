# Custom Patches for Evolution API

This repository is a fork of [EvolutionAPI/Baileys](https://github.com/EvolutionAPI/Baileys), which itself is a fork of [WhiskeySockets/Baileys](https://github.com/WhiskeySockets/Baileys).

## 🔗 Inheritance Chain
```
WhiskeySockets/Baileys (original)
    ↓
EvolutionAPI/Baileys (Evolution API modifications)
    ↓
kay0ramon/Baileys (this fork - additional critical fixes)
```

## 🔧 Custom Patches Applied

### 1. Advanced @lid Resolution (Fix "Bad MAC" Errors)
**Problem**: WhatsApp sends temporary @lid identifiers for new contacts, causing "Bad MAC" decryption errors and session failures.

**Solution**: Resolve @lid to real JID (using sender_pn/participant_pn) BEFORE any decryption attempt.

**Files Modified**:
- `src/Utils/decode-wa-message.ts` - Added @lid resolution in message decoding
- `src/Socket/messages-recv.ts` - Added pre-decryption @lid resolution

**Key Changes**:
```typescript
// Before decryption, resolve @lid
if (chatId?.includes('@lid') && stanza?.attrs?.sender_pn) {
    chatId = stanza.attrs.sender_pn
}
```

### 2. SenderPn and ParticipantPn Field Preservation
**Problem**: Loss of real sender information when using temporary IDs

**Solution**: Store and map sender_pn and participant_pn fields in message keys

**Impact**: Ensures proper contact identification even with @lid

## 🎯 Why These Patches?

Evolution API 2.2.3 experiences critical issues with:
- ❌ New WhatsApp contacts using @lid temporary identifiers
- ❌ Decryption failures causing session drops ("Bad MAC" errors)
- ❌ Contact identification problems in groups

These patches provide production-ready fixes tested in real-world scenarios.

## 📦 Installation

### In your Evolution API package.json:
```json
{
  "dependencies": {
    "baileys": "github:kay0ramon/Baileys#custom-patches"
  }
}
```

### Or use the specific version tag:
```json
{
  "dependencies": {
    "baileys": "github:kay0ramon/Baileys#v6.7.18-evolution-custom"
  }
}
```

## 🔄 Syncing with Upstream

```bash
# Pull Evolution API updates
git fetch evolution
git merge evolution/master

# Pull original Baileys updates (careful!)
git fetch whiskeysockets
# Cherry-pick specific commits if needed
```

## 📝 Testing

After installing in Evolution API:
1. Messages from new contacts should not cause "Bad MAC" errors
2. @lid identifiers should be automatically resolved
3. Check logs for: `@lid resolution:` messages

## 🐛 Known Issues

- @lid resolution requires sender_pn/participant_pn fields from WhatsApp
- Some edge cases with multiple devices might still occur

## 📚 References

- [Evolution API Issue Tracker](https://github.com/EvolutionAPI/evolution-api/issues)
- [Original Baileys Documentation](https://github.com/WhiskeySockets/Baileys)
- Evolution API 2.2.3 MD Documentation

## 📄 License

Same as original Baileys - MIT License