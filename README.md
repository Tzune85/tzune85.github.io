# Tzune Labs
A bilingual (English/Italian), buildless portfolio for tzune.dev.

## Preview
Open index.html in any current browser. No npm, build tool, tracking, cookies, or backend required. Keep assets/ next to index.html.

## Publish with GitHub Pages
1. Create a new public repository such as Tzune85/tzune85.github.io (unless you already use that repository).
2. Commit index.html, assets/ and .nojekyll to its main branch.
3. In repository Settings → Pages, choose Deploy from a branch, select main and /(root), then Save.
4. Verify the custom domain through GitHub Pages domain verification before attaching tzune.dev to this repository. Add the custom domain in Settings → Pages, then configure the public web DNS records at Porkbun using the addresses specified in GitHub's official documentation. Replace the Porkbun parking records as appropriate; leave the Purelymail MX, SPF, DKIM, DMARC, ownership, autoconfig and autodiscover records untouched.
5. Enable Enforce HTTPS. The .dev TLD requires HTTPS. Wait for DNS and certificate provisioning.
6. Verify tzune.dev and test the three email addresses again.

GitHub Pages documentation: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site

## Updating content
Text strings in index.html carry data-en and data-it values. Update both translations as well as the initial English text.
SC Wrist Companion has a bilingual product page at `scwristcompanion/` (English) and `scwristcompanion/it/` (Italian); both use `scwristcompanion/product.css`. Update both pages together. Windows downloads link to the public distribution repository’s latest release; the source repository remains private. Update the Wear OS availability and add the Play Store link when approved. The existing privacy policy URLs remain stable.

The workbench image is a generated conceptual image, not a screenshot of the actual app. The Tzune Labs digital-anvil mark lives in `assets/tzune-labs-mark.svg`. The matching favicon is provided in SVG and PNG formats.
