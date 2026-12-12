# Minecraft Code Breaking Changes
## 1.19.4
Current master

## 1.20.0
- `DrawableHelper` is replaced with `DrawContext`
- `MatrixStack` parameters are replaced with `DrawContext` in most GUI.
- `drawTextureQuad` is no longer static and no longer takes a matrix stack as parameter
- `drawTextureQuad` now takes a texture ID as parameter; calling `RenderSystem.setShaderTexture` is no longer required in those places.
- `RenderSystem.enableBlend` needs to be called in more places.
- Vertex Consumer is now provided in the draw context.

## 1.20.5
- `InGameHud::render` was completely revamped, requiring a new mixin injection point. On the bright side, the injection point in this version looks infinitely cleaner.

## 1.21
- Main Hud render now takes a `RenderTickCounter`, instead of a straight up float.

## 1.21.2
- Most `DrawContext.draw_xxx` now require a render layer as parameters. Existing parameters were rearranged.
- The VertexConsummerProvider is no longer directly accessible for rendering text with outline.

## 1.21.4
- `ResourceMetadataReader` was replaced with `ResourceMetadataReader`, which must now be backed by a codec.

## 1.21.6
- `DrawContext::getMatrices` now returns a standard `Matrix3x2fStack`, instead of Mojang's own `MatrixStack`
- `DrawContext::draw_xxx` now take a render pipeline instead of a render layer.
- The order of the coordinates in `DrawContext::drawTextureQuad` has changed. (And is now completely inconsistent with itself.)
- `Drawcontext::drawTextureQuad` no longer requires an accessor.
- `Drawcontext` no longer provides a vertex provider.
- `TextRenderer::drawWithOutline` is now incompatible with the data from the draw context.

## 26.1
Mojmapocalypse

## 26.3
- Something In the fabric API resource reload api changed, and the new deprecated classes are broken. Simply recompiling fixes it.

## 26.4
### Backward Compatible
- Fabric Api's `HudElement` takes a different set of parameters. Both versions can be implemented in the same class.
