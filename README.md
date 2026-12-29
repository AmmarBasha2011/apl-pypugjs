Last updated: 2026-12-17

# مكتبة pypugjs للغة APL

مكتبة pypugjs للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `pypugjs`.

## التثبيت

```
عمار مكتبة تحميل pypugjs
```

أو من داخل مشروعك:

```apl
استورد pypugjs
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `pypugjs`، فلازم تكون متسطبة:

```
pip install pypugjs
```

## الكلمات اللي بتضيفها

**271 عنصراً عربياً** (الدوال: 264، الثوابت: 7).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `بيبوجس_بارسير_بارسير` | `pypugjs.parser.Parser` | دالة |
| `بيبوجس_بارسير_بارسير_ادفانك` | `pypugjs.parser.Parser.advance` | دالة |
| `بيبوجس_بارسير_بارسير_اطّلع` | `pypugjs.parser.Parser.peek` | دالة |
| `بيبوجس_بارسير_بارسير_اكسيبت` | `pypugjs.parser.Parser.accept` | دالة |
| `بيبوجس_بارسير_بارسير_بارس` | `pypugjs.parser.Parser.parse` | دالة |
| `بيبوجس_بارسير_بارسير_بارس_AST_صفّي` | `pypugjs.parser.Parser.parseASTFilter` | دالة |
| `بيبوجس_بارسير_بارسير_بارس_استدعاء` | `pypugjs.parser.Parser.parseCall` | دالة |
| `بيبوجس_بارسير_بارسير_بارس_اسيجنمينت` | `pypugjs.parser.Parser.parseAssignment` | دالة |
| `بيبوجس_بارسير_بارسير_بارس_بلوك` | `pypugjs.parser.Parser.parseBlock` | دالة |
| `بيبوجس_بارسير_بارسير_بارس_بلوك_يكسبانسيون` | `pypugjs.parser.Parser.parseBlockExpansion` | دالة |
| `بيبوجس_بارسير_بارسير_بارس_تاج` | `pypugjs.parser.Parser.parseTag` | دالة |
| `بيبوجس_بارسير_بارسير_بارس_تضمين` | `pypugjs.parser.Parser.parseInclude` | دالة |
| `بيبوجس_بارسير_بارسير_بارس_دوكتيب` | `pypugjs.parser.Parser.parseDoctype` | دالة |
| `بيبوجس_بارسير_بارسير_بارس_صفّي` | `pypugjs.parser.Parser.parseFilter` | دالة |
| `بيبوجس_بارسير_بارسير_بارس_كود` | `pypugjs.parser.Parser.parseCode` | دالة |
| `بيبوجس_بارسير_بارسير_بارس_كومينت` | `pypugjs.parser.Parser.parseComment` | دالة |
| `بيبوجس_بارسير_بارسير_بارس_كونديتيونال` | `pypugjs.parser.Parser.parseConditional` | دالة |
| `بيبوجس_بارسير_بارسير_بارس_ميكسين` | `pypugjs.parser.Parser.parseMixin` | دالة |
| `بيبوجس_بارسير_بارسير_بارس_نص` | `pypugjs.parser.Parser.parseString` | دالة |
| `بيبوجس_بارسير_بارسير_بارس_نص_2` | `pypugjs.parser.Parser.parseText` | دالة |
| `بيبوجس_بارسير_بارسير_بارس_نص_بلوك` | `pypugjs.parser.Parser.parseTextBlock` | دالة |
| `بيبوجس_بارسير_بارسير_بارس_يتش` | `pypugjs.parser.Parser.parseEach` | دالة |
| `بيبوجس_بارسير_بارسير_بارس_يكسبر` | `pypugjs.parser.Parser.parseExpr` | دالة |
| `بيبوجس_بارسير_بارسير_بارس_يكستيندس` | `pypugjs.parser.Parser.parseExtends` | دالة |
| `بيبوجس_بارسير_بارسير_بروسيس_تاج_نص` | `pypugjs.parser.Parser.processTagText` | دالة |
| `بيبوجس_بارسير_بارسير_بروسيس_ينلين` | `pypugjs.parser.Parser.processInline` | دالة |
| `بيبوجس_بارسير_بارسير_بلوك` | `pypugjs.parser.Parser.block` | دالة |
| `بيبوجس_بارسير_بارسير_سطر` | `pypugjs.parser.Parser.line` | دالة |
| `بيبوجس_بارسير_بارسير_سكيب` | `pypugjs.parser.Parser.skip` | دالة |
| `بيبوجس_بارسير_بارسير_كونتيكست` | `pypugjs.parser.Parser.context` | دالة |
| `بيبوجس_بارسير_بارسير_لوكاهيد` | `pypugjs.parser.Parser.lookahead` | دالة |
| `بيبوجس_بارسير_بارسير_يكسبيكت` | `pypugjs.parser.Parser.expect` | دالة |
| `بيبوجس_رونتيم_اترس` | `pypugjs.runtime.attrs` | دالة |
| `بيبوجس_رونتيم_افتح` | `pypugjs.runtime.open` | دالة |
| `بيبوجس_رونتيم_جلب_كارديناليتي` | `pypugjs.runtime.get_cardinality` | دالة |
| `بيبوجس_رونتيم_هل_مابينج` | `pypugjs.runtime.is_mapping` | دالة |
| `بيبوجس_رونتيم_هل_يتيرابل` | `pypugjs.runtime.is_iterable` | دالة |
| `بيبوجس_رونتيم_يتيراتيون` | `pypugjs.runtime.iteration` | دالة |
| `بيبوجس_رونتيم_يسكاب` | `pypugjs.runtime.escape` | دالة |
| `بيبوجس_سيمبل_كونفيرت` | `pypugjs.simple_convert` | دالة |
| `بيبوجس_فيلتيرس_ريجيستير_صفّي` | `pypugjs.filters.register_filter` | دالة |
| `بيبوجس_فيلتيرس_كداتا_صفّي` | `pypugjs.filters.cdata_filter` | دالة |
| `بيبوجس_فيلتيرس_ماركدون_صفّي` | `pypugjs.filters.markdown_filter` | دالة |
| `بيبوجس_كومبيلير_كومبيلير` | `pypugjs.compiler.Compiler` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_اتريبوتيس` | `pypugjs.compiler.Compiler.attributes` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_بوفير` | `pypugjs.compiler.Compiler.buffer` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_ريجيستير_اوتوكلوسيكود` | `pypugjs.compiler.Compiler.register_autoclosecode` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_ريجيستير_صفّي` | `pypugjs.compiler.Compiler.register_filter` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_ضبط_دوكتيب` | `pypugjs.compiler.Compiler.setDoctype` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_فار_بروسيسور` | `pypugjs.compiler.Compiler.var_processor` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_فورمات_مسار` | `pypugjs.compiler.Compiler.format_path` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_فيسيت` | `pypugjs.compiler.Compiler.visit` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_فيسيت_اتريبوتيس` | `pypugjs.compiler.Compiler.visitAttributes` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_فيسيت_اسيجنمينت` | `pypugjs.compiler.Compiler.visitAssignment` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_فيسيت_بلوك` | `pypugjs.compiler.Compiler.visitBlock` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_فيسيت_بلوك_كومينت` | `pypugjs.compiler.Compiler.visitBlockComment` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_فيسيت_تاج` | `pypugjs.compiler.Compiler.visitTag` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_فيسيت_تضمين` | `pypugjs.compiler.Compiler.visitInclude` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_فيسيت_دوكتيب` | `pypugjs.compiler.Compiler.visitDoctype` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_فيسيت_ديناميك_اتريبوتيس` | `pypugjs.compiler.Compiler.visitDynamicAttributes` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_فيسيت_صفّي` | `pypugjs.compiler.Compiler.visitFilter` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_فيسيت_فار` | `pypugjs.compiler.Compiler.visitVar` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_فيسيت_كود` | `pypugjs.compiler.Compiler.visitCode` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_فيسيت_كود_بلوك` | `pypugjs.compiler.Compiler.visitCodeBlock` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_فيسيت_كومينت` | `pypugjs.compiler.Compiler.visitComment` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_فيسيت_كونديتيونال` | `pypugjs.compiler.Compiler.visitConditional` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_فيسيت_ليتيرال` | `pypugjs.compiler.Compiler.visitLiteral` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_فيسيت_ميكسين` | `pypugjs.compiler.Compiler.visitMixin` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_فيسيت_نص` | `pypugjs.compiler.Compiler.visitString` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_فيسيت_نص_2` | `pypugjs.compiler.Compiler.visitText` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_فيسيت_نود` | `pypugjs.compiler.Compiler.visitNode` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_فيسيت_يتش` | `pypugjs.compiler.Compiler.visitEach` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_فيسيت_يكستيندس` | `pypugjs.compiler.Compiler.visitExtends` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_كومبيل` | `pypugjs.compiler.Compiler.compile` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_كومبيل_توب` | `pypugjs.compiler.Compiler.compile_top` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_هتمل_يسكاب` | `pypugjs.compiler.Compiler.html_escape` | دالة |
| `بيبوجس_كومبيلير_كومبيلير_ينتيربولات` | `pypugjs.compiler.Compiler.interpolate` | دالة |
| `بيبوجس_كونفيرت_كونفيرت_ملف` | `pypugjs.convert.convert_file` | دالة |
| `بيبوجس_ليكسير_توكين` | `pypugjs.lexer.Token` | دالة |
| `بيبوجس_ليكسير_ديتيكت_كلوسينج_براكيت` | `pypugjs.lexer.detect_closing_bracket` | دالة |
| `بيبوجس_ليكسير_ريبلاك_نص_براكيتس` | `pypugjs.lexer.replace_string_brackets` | دالة |
| `بيبوجس_ليكسير_ريجيكسيك` | `pypugjs.lexer.regexec` | دالة |
| `بيبوجس_ليكسير_ليكسير` | `pypugjs.lexer.Lexer` | دالة |
| `بيبوجس_ليكسير_ليكسير_ألحق` | `pypugjs.lexer.Lexer.append` | دالة |
| `بيبوجس_ليكسير_ليكسير_اترس` | `pypugjs.lexer.Lexer.attrs` | دالة |
| `بيبوجس_ليكسير_ليكسير_ادفانك` | `pypugjs.lexer.Lexer.advance` | دالة |
| `بيبوجس_ليكسير_ليكسير_استدعاء` | `pypugjs.lexer.Lexer.call` | دالة |
| `بيبوجس_ليكسير_ليكسير_استهلك` | `pypugjs.lexer.Lexer.consume` | دالة |
| `بيبوجس_ليكسير_ليكسير_استهلك_بلانك` | `pypugjs.lexer.Lexer.consumeBlank` | دالة |
| `بيبوجس_ليكسير_ليكسير_اسيجنمينت` | `pypugjs.lexer.Lexer.assignment` | دالة |
| `بيبوجس_ليكسير_ليكسير_التالي` | `pypugjs.lexer.Lexer.next` | دالة |
| `بيبوجس_ليكسير_ليكسير_بروسيس_ينلين` | `pypugjs.lexer.Lexer.processInline` | دالة |
| `بيبوجس_ليكسير_ليكسير_بريبيند` | `pypugjs.lexer.Lexer.prepend` | دالة |
| `بيبوجس_ليكسير_ليكسير_بلانك` | `pypugjs.lexer.Lexer.blank` | دالة |
| `بيبوجس_ليكسير_ليكسير_بلوك` | `pypugjs.lexer.Lexer.block` | دالة |
| `بيبوجس_ليكسير_ليكسير_بيبيليس_نص` | `pypugjs.lexer.Lexer.pipelessText` | دالة |
| `بيبوجس_ليكسير_ليكسير_تاج` | `pypugjs.lexer.Lexer.tag` | دالة |
| `بيبوجس_ليكسير_ليكسير_تضمين` | `pypugjs.lexer.Lexer.include` | دالة |
| `بيبوجس_ليكسير_ليكسير_توك` | `pypugjs.lexer.Lexer.tok` | دالة |
| `بيبوجس_ليكسير_ليكسير_دوكتيب` | `pypugjs.lexer.Lexer.doctype` | دالة |
| `بيبوجس_ليكسير_ليكسير_ديفير` | `pypugjs.lexer.Lexer.defer` | دالة |
| `بيبوجس_ليكسير_ليكسير_ديفيريد` | `pypugjs.lexer.Lexer.deferred` | دالة |
| `بيبوجس_ليكسير_ليكسير_ستاشيد` | `pypugjs.lexer.Lexer.stashed` | دالة |
| `بيبوجس_ليكسير_ليكسير_سكان` | `pypugjs.lexer.Lexer.scan` | دالة |
| `بيبوجس_ليكسير_ليكسير_سكان_ينلين` | `pypugjs.lexer.Lexer.scanInline` | دالة |
| `بيبوجس_ليكسير_ليكسير_سكان_ينلين_بروسيس` | `pypugjs.lexer.Lexer.scanInlineProcess` | دالة |
| `بيبوجس_ليكسير_ليكسير_صفّي` | `pypugjs.lexer.Lexer.filter` | دالة |
| `بيبوجس_ليكسير_ليكسير_فهرس_من_ديليميتيرس` | `pypugjs.lexer.Lexer.indexOfDelimiters` | دالة |
| `بيبوجس_ليكسير_ليكسير_كابتور_يندينت` | `pypugjs.lexer.Lexer.captureIndent` | دالة |
| `بيبوجس_ليكسير_ليكسير_كلاس_اسم` | `pypugjs.lexer.Lexer.className` | دالة |
| `بيبوجس_ليكسير_ليكسير_كود` | `pypugjs.lexer.Lexer.code` | دالة |
| `بيبوجس_ليكسير_ليكسير_كولون` | `pypugjs.lexer.Lexer.colon` | دالة |
| `بيبوجس_ليكسير_ليكسير_كومينت` | `pypugjs.lexer.Lexer.comment` | دالة |
| `بيبوجس_ليكسير_ليكسير_كونديتيونال` | `pypugjs.lexer.Lexer.conditional` | دالة |
| `بيبوجس_ليكسير_ليكسير_لوكاهيد` | `pypugjs.lexer.Lexer.lookahead` | دالة |
| `بيبوجس_ليكسير_ليكسير_مولتيلين_كود` | `pypugjs.lexer.Lexer.multilineCode` | دالة |
| `بيبوجس_ليكسير_ليكسير_ميكسين` | `pypugjs.lexer.Lexer.mixin` | دالة |
| `بيبوجس_ليكسير_ليكسير_نص` | `pypugjs.lexer.Lexer.string` | دالة |
| `بيبوجس_ليكسير_ليكسير_نص_2` | `pypugjs.lexer.Lexer.text` | دالة |
| `بيبوجس_ليكسير_ليكسير_نص_بلوك_بدء` | `pypugjs.lexer.Lexer.textBlockStart` | دالة |
| `بيبوجس_ليكسير_ليكسير_نص_بلوك_كونتينوي` | `pypugjs.lexer.Lexer.textBlockContinue` | دالة |
| `بيبوجس_ليكسير_ليكسير_يتش` | `pypugjs.lexer.Lexer.each` | دالة |
| `بيبوجس_ليكسير_ليكسير_يد` | `pypugjs.lexer.Lexer.id` | دالة |
| `بيبوجس_ليكسير_ليكسير_يكستيندس` | `pypugjs.lexer.Lexer.extends` | دالة |
| `بيبوجس_ليكسير_ليكسير_يندينت` | `pypugjs.lexer.Lexer.indent` | دالة |
| `بيبوجس_ليكسير_ليكسير_يوس` | `pypugjs.lexer.Lexer.eos` | دالة |
| `بيبوجس_ليكسير_ينلين_ليكسير` | `pypugjs.lexer.InlineLexer` | دالة |
| `بيبوجس_ليكسير_ينلين_ليكسير_التالي` | `pypugjs.lexer.InlineLexer.next` | دالة |
| `بيبوجس_نوديس_اسيجنمينت` | `pypugjs.nodes.Assignment` | دالة |
| `بيبوجس_نوديس_بلوك` | `pypugjs.nodes.Block` | دالة |
| `بيبوجس_نوديس_بلوك_ألحق` | `pypugjs.nodes.Block.append` | دالة |
| `بيبوجس_نوديس_بلوك_بريبيند` | `pypugjs.nodes.Block.prepend` | دالة |
| `بيبوجس_نوديس_بلوك_ريبلاك` | `pypugjs.nodes.Block.replace` | دالة |
| `بيبوجس_نوديس_بلوك_كومينت` | `pypugjs.nodes.BlockComment` | دالة |
| `بيبوجس_نوديس_بلوك_هل_يمبتي` | `pypugjs.nodes.Block.isEmpty` | دالة |
| `بيبوجس_نوديس_بلوك_ونشيفت` | `pypugjs.nodes.Block.unshift` | دالة |
| `بيبوجس_نوديس_تاج` | `pypugjs.nodes.Tag` | دالة |
| `بيبوجس_نوديس_تاج_احذف_اتريبوت` | `pypugjs.nodes.Tag.removeAttribute` | دالة |
| `بيبوجس_نوديس_تاج_جلب_اتريبوت` | `pypugjs.nodes.Tag.getAttribute` | دالة |
| `بيبوجس_نوديس_تاج_ستاتيك` | `pypugjs.nodes.Tag.static` | دالة |
| `بيبوجس_نوديس_تاج_ضبط_اتريبوت` | `pypugjs.nodes.Tag.setAttribute` | دالة |
| `بيبوجس_نوديس_تضمين` | `pypugjs.nodes.Include` | دالة |
| `بيبوجس_نوديس_دوكتيب` | `pypugjs.nodes.Doctype` | دالة |
| `بيبوجس_نوديس_صفّي` | `pypugjs.nodes.Filter` | دالة |
| `بيبوجس_نوديس_كود` | `pypugjs.nodes.Code` | دالة |
| `بيبوجس_نوديس_كود_بلوك` | `pypugjs.nodes.CodeBlock` | دالة |
| `بيبوجس_نوديس_كومينت` | `pypugjs.nodes.Comment` | دالة |
| `بيبوجس_نوديس_كونديتيونال` | `pypugjs.nodes.Conditional` | دالة |
| `بيبوجس_نوديس_كونديتيونال_ألحق` | `pypugjs.nodes.Conditional.append` | دالة |
| `بيبوجس_نوديس_كونديتيونال_كان_ألحق` | `pypugjs.nodes.Conditional.can_append` | دالة |
| `بيبوجس_نوديس_ليتيرال` | `pypugjs.nodes.Literal` | دالة |
| `بيبوجس_نوديس_ميكسين` | `pypugjs.nodes.Mixin` | دالة |
| `بيبوجس_نوديس_نص` | `pypugjs.nodes.String` | دالة |
| `بيبوجس_نوديس_نص_2` | `pypugjs.nodes.Text` | دالة |
| `بيبوجس_نوديس_نص_ألحق` | `pypugjs.nodes.Text.append` | دالة |
| `بيبوجس_نوديس_نود` | `pypugjs.nodes.Node` | دالة |
| `بيبوجس_نوديس_يتش` | `pypugjs.nodes.Each` | دالة |
| `بيبوجس_نوديس_يكستيندس` | `pypugjs.nodes.Extends` | دالة |
| `بيبوجس_وتيلس_بروسيس` | `pypugjs.utils.process` | دالة |
| `بيبوجس_وتيلس_وديكت` | `pypugjs.utils.odict` | دالة |
| `بيبوجس_وتيلس_وديكت_اسحب` | `pypugjs.utils.odict.pop` | دالة |
| `بيبوجس_وتيلس_وديكت_اسحب_عنصراً` | `pypugjs.utils.odict.popitem` | دالة |
| `بيبوجس_وتيلس_وديكت_اعكس` | `pypugjs.utils.odict.reverse` | دالة |
| `بيبوجس_وتيلس_وديكت_امسح` | `pypugjs.utils.odict.clear` | دالة |
| `بيبوجس_وتيلس_وديكت_انسخ` | `pypugjs.utils.odict.copy` | دالة |
| `بيبوجس_وتيلس_وديكت_بينديكس` | `pypugjs.utils.odict.byindex` | دالة |
| `بيبوجس_وتيلس_وديكت_حدّث` | `pypugjs.utils.odict.update` | دالة |
| `بيبوجس_وتيلس_وديكت_رتّب` | `pypugjs.utils.odict.sort` | دالة |
| `بيبوجس_وتيلس_وديكت_ضبط_افتراضي` | `pypugjs.utils.odict.setdefault` | دالة |
| `بيبوجس_وتيلس_وديكت_عناصر` | `pypugjs.utils.odict.items` | دالة |
| `بيبوجس_وتيلس_وديكت_فرومكيس` | `pypugjs.utils.odict.fromkeys` | دالة |
| `بيبوجس_وتيلس_وديكت_فهرس` | `pypugjs.utils.odict.index` | دالة |
| `بيبوجس_وتيلس_وديكت_قيم` | `pypugjs.utils.odict.values` | دالة |
| `بيبوجس_وتيلس_وديكت_مفاتيح` | `pypugjs.utils.odict.keys` | دالة |
| `بيبوجس_وتيلس_وديكت_يتيرفالويس` | `pypugjs.utils.odict.itervalues` | دالة |
| `بيبوجس_وتيلس_وديكت_يتيركيس` | `pypugjs.utils.odict.iterkeys` | دالة |
| `بيبوجس_وتيلس_وديكت_يتيريتيمس` | `pypugjs.utils.odict.iteritems` | دالة |
| `بيبوجس_يكست_تورنادو_باتش_تورنادو` | `pypugjs.ext.tornado.patch_tornado` | دالة |
| `بيبوجس_يكست_تورنادو_تيمبلات` | `pypugjs.ext.tornado.Template` | دالة |
| `بيبوجس_يكست_تورنادو_كومبيلير` | `pypugjs.ext.tornado.Compiler` | دالة |
| `بيبوجس_يكست_تورنادو_كومبيلير_اتريبوتيس` | `pypugjs.ext.tornado.Compiler.attributes` | دالة |
| `بيبوجس_يكست_تورنادو_كومبيلير_فيسيت_اسيجنمينت` | `pypugjs.ext.tornado.Compiler.visitAssignment` | دالة |
| `بيبوجس_يكست_تورنادو_كومبيلير_فيسيت_كود` | `pypugjs.ext.tornado.Compiler.visitCode` | دالة |
| `بيبوجس_يكست_تورنادو_كومبيلير_فيسيت_كود_بلوك` | `pypugjs.ext.tornado.Compiler.visitCodeBlock` | دالة |
| `بيبوجس_يكست_تورنادو_كومبيلير_فيسيت_كونديتيونال` | `pypugjs.ext.tornado.Compiler.visitConditional` | دالة |
| `بيبوجس_يكست_تورنادو_كومبيلير_فيسيت_ميكسين` | `pypugjs.ext.tornado.Compiler.visitMixin` | دالة |
| `بيبوجس_يكست_تورنادو_كومبيلير_فيسيت_يتش` | `pypugjs.ext.tornado.Compiler.visitEach` | دالة |
| `بيبوجس_يكست_تورنادو_كومبيلير_ينتيربولات` | `pypugjs.ext.tornado.Compiler.interpolate` | دالة |
| `بيبوجس_يكست_جينجا_اترس` | `pypugjs.ext.jinja.attrs` | دالة |
| `بيبوجس_يكست_جينجا_بي_بوج_JS_يكستينسيون` | `pypugjs.ext.jinja.PyPugJSExtension` | دالة |
| `بيبوجس_يكست_جينجا_بي_بوج_JS_يكستينسيون_بريبروسيس` | `pypugjs.ext.jinja.PyPugJSExtension.preprocess` | دالة |
| `بيبوجس_يكست_جينجا_كومبيلير` | `pypugjs.ext.jinja.Compiler` | دالة |
| `بيبوجس_يكست_جينجا_كومبيلير_اتريبوتيس` | `pypugjs.ext.jinja.Compiler.attributes` | دالة |
| `بيبوجس_يكست_جينجا_كومبيلير_فيسيت_اسيجنمينت` | `pypugjs.ext.jinja.Compiler.visitAssignment` | دالة |
| `بيبوجس_يكست_جينجا_كومبيلير_فيسيت_تضمين` | `pypugjs.ext.jinja.Compiler.visitInclude` | دالة |
| `بيبوجس_يكست_جينجا_كومبيلير_فيسيت_كود` | `pypugjs.ext.jinja.Compiler.visitCode` | دالة |
| `بيبوجس_يكست_جينجا_كومبيلير_فيسيت_كود_بلوك` | `pypugjs.ext.jinja.Compiler.visitCodeBlock` | دالة |
| `بيبوجس_يكست_جينجا_كومبيلير_فيسيت_ميكسين` | `pypugjs.ext.jinja.Compiler.visitMixin` | دالة |
| `بيبوجس_يكست_جينجا_كومبيلير_فيسيت_يتش` | `pypugjs.ext.jinja.Compiler.visitEach` | دالة |
| `بيبوجس_يكست_جينجا_كومبيلير_ينتيربولات` | `pypugjs.ext.jinja.Compiler.interpolate` | دالة |
| `بيبوجس_يكست_دجانجو_تيمبلاتيتاجس_حمّل_ماكروس_نود` | `pypugjs.ext.django.templatetags.LoadMacrosNode` | دالة |
| `بيبوجس_يكست_دجانجو_تيمبلاتيتاجس_حمّل_ماكروس_نود_ريندير` | `pypugjs.ext.django.templatetags.LoadMacrosNode.render` | دالة |
| `بيبوجس_يكست_دجانجو_تيمبلاتيتاجس_دو_ضبط` | `pypugjs.ext.django.templatetags.do_set` | دالة |
| `بيبوجس_يكست_دجانجو_تيمبلاتيتاجس_دو_لودماكروس` | `pypugjs.ext.django.templatetags.do_loadmacros` | دالة |
| `بيبوجس_يكست_دجانجو_تيمبلاتيتاجس_دو_ماكرو` | `pypugjs.ext.django.templatetags.do_macro` | دالة |
| `بيبوجس_يكست_دجانجو_تيمبلاتيتاجس_دو_وسيماكرو` | `pypugjs.ext.django.templatetags.do_usemacro` | دالة |
| `بيبوجس_يكست_دجانجو_تيمبلاتيتاجس_دو_يفالوات` | `pypugjs.ext.django.templatetags.do_evaluate` | دالة |
| `بيبوجس_يكست_دجانجو_تيمبلاتيتاجس_ديفين_ماكرو_نود` | `pypugjs.ext.django.templatetags.DefineMacroNode` | دالة |
| `بيبوجس_يكست_دجانجو_تيمبلاتيتاجس_ديفين_ماكرو_نود_ريندير` | `pypugjs.ext.django.templatetags.DefineMacroNode.render` | دالة |
| `بيبوجس_يكست_دجانجو_تيمبلاتيتاجس_سيتير` | `pypugjs.ext.django.templatetags.Setter` | دالة |
| `بيبوجس_يكست_دجانجو_تيمبلاتيتاجس_سيتير_ريندير` | `pypugjs.ext.django.templatetags.Setter.render` | دالة |
| `بيبوجس_يكست_دجانجو_تيمبلاتيتاجس_وس_ماكرو_نود` | `pypugjs.ext.django.templatetags.UseMacroNode` | دالة |
| `بيبوجس_يكست_دجانجو_تيمبلاتيتاجس_وس_ماكرو_نود_ريندير` | `pypugjs.ext.django.templatetags.UseMacroNode.render` | دالة |
| `بيبوجس_يكست_دجانجو_تيمبلاتيتاجس_يفالواتور` | `pypugjs.ext.django.templatetags.Evaluator` | دالة |
| `بيبوجس_يكست_دجانجو_تيمبلاتيتاجس_يفالواتور_ريندير` | `pypugjs.ext.django.templatetags.Evaluator.render` | دالة |
| `بيبوجس_يكست_دجانجو_كومبيلير_ديكورات_تيمبلاتيز` | `pypugjs.ext.django.compiler.decorate_templatize` | دالة |
| `بيبوجس_يكست_دجانجو_كومبيلير_كومبيلير` | `pypugjs.ext.django.compiler.Compiler` | دالة |
| `بيبوجس_يكست_دجانجو_كومبيلير_كومبيلير_اتريبوتيس` | `pypugjs.ext.django.compiler.Compiler.attributes` | دالة |
| `بيبوجس_يكست_دجانجو_كومبيلير_كومبيلير_فيسيت_اسيجنمينت` | `pypugjs.ext.django.compiler.Compiler.visitAssignment` | دالة |
| `بيبوجس_يكست_دجانجو_كومبيلير_كومبيلير_فيسيت_كود` | `pypugjs.ext.django.compiler.Compiler.visitCode` | دالة |
| `بيبوجس_يكست_دجانجو_كومبيلير_كومبيلير_فيسيت_كود_بلوك` | `pypugjs.ext.django.compiler.Compiler.visitCodeBlock` | دالة |
| `بيبوجس_يكست_دجانجو_كومبيلير_كومبيلير_فيسيت_ميكسين` | `pypugjs.ext.django.compiler.Compiler.visitMixin` | دالة |
| `بيبوجس_يكست_دجانجو_كومبيلير_ينابل_بوج_ترانسلاتيونس` | `pypugjs.ext.django.compiler.enable_pug_translations` | دالة |
| `بيبوجس_يكست_دجانجو_لودير_لودير` | `pypugjs.ext.django.loader.Loader` | دالة |
| `بيبوجس_يكست_دجانجو_لودير_لودير_تضمين_بوج_ساورسيس` | `pypugjs.ext.django.loader.Loader.include_pug_sources` | دالة |
| `بيبوجس_يكست_دجانجو_لودير_لودير_جلب_تيمبلات` | `pypugjs.ext.django.loader.Loader.get_template` | دالة |
| `بيبوجس_يكست_دجانجو_لودير_لودير_جلب_كونتينتس` | `pypugjs.ext.django.loader.Loader.get_contents` | دالة |
| `بيبوجس_يكست_ماكو_بريبروسيسور` | `pypugjs.ext.mako.preprocessor` | دالة |
| `بيبوجس_يكست_ماكو_كومبيلير` | `pypugjs.ext.mako.Compiler` | دالة |
| `بيبوجس_يكست_ماكو_كومبيلير_اتريبوتيس` | `pypugjs.ext.mako.Compiler.attributes` | دالة |
| `بيبوجس_يكست_ماكو_كومبيلير_فيسيت_اسيجنمينت` | `pypugjs.ext.mako.Compiler.visitAssignment` | دالة |
| `بيبوجس_يكست_ماكو_كومبيلير_فيسيت_تضمين` | `pypugjs.ext.mako.Compiler.visitInclude` | دالة |
| `بيبوجس_يكست_ماكو_كومبيلير_فيسيت_فار` | `pypugjs.ext.mako.Compiler.visitVar` | دالة |
| `بيبوجس_يكست_ماكو_كومبيلير_فيسيت_كود` | `pypugjs.ext.mako.Compiler.visitCode` | دالة |
| `بيبوجس_يكست_ماكو_كومبيلير_فيسيت_كود_بلوك` | `pypugjs.ext.mako.Compiler.visitCodeBlock` | دالة |
| `بيبوجس_يكست_ماكو_كومبيلير_فيسيت_كونديتيونال` | `pypugjs.ext.mako.Compiler.visitConditional` | دالة |
| `بيبوجس_يكست_ماكو_كومبيلير_فيسيت_ميكسين` | `pypugjs.ext.mako.Compiler.visitMixin` | دالة |
| `بيبوجس_يكست_ماكو_كومبيلير_فيسيت_يتش` | `pypugjs.ext.mako.Compiler.visitEach` | دالة |
| `بيبوجس_يكست_ماكو_كومبيلير_فيسيت_يكستيندس` | `pypugjs.ext.mako.Compiler.visitExtends` | دالة |
| `بيبوجس_يكست_ماكو_كومبيلير_كومبيل_توب` | `pypugjs.ext.mako.Compiler.compile_top` | دالة |
| `بيبوجس_يكست_ماكو_كومبيلير_ينتيربولات` | `pypugjs.ext.mako.Compiler.interpolate` | دالة |
| `بيبوجس_يكست_هتمل_بروسيس_بارام` | `pypugjs.ext.html.process_param` | دالة |
| `بيبوجس_يكست_هتمل_بروسيس_بوجس` | `pypugjs.ext.html.process_pugjs` | دالة |
| `بيبوجس_يكست_هتمل_كومبيلير` | `pypugjs.ext.html.Compiler` | دالة |
| `بيبوجس_يكست_هتمل_كومبيلير_اتريبوتيس` | `pypugjs.ext.html.Compiler.attributes` | دالة |
| `بيبوجس_يكست_هتمل_كومبيلير_فيسيت_اسيجنمينت` | `pypugjs.ext.html.Compiler.visitAssignment` | دالة |
| `بيبوجس_يكست_هتمل_كومبيلير_فيسيت_تضمين` | `pypugjs.ext.html.Compiler.visitInclude` | دالة |
| `بيبوجس_يكست_هتمل_كومبيلير_فيسيت_ديناميك_اتريبوتيس` | `pypugjs.ext.html.Compiler.visitDynamicAttributes` | دالة |
| `بيبوجس_يكست_هتمل_كومبيلير_فيسيت_كود` | `pypugjs.ext.html.Compiler.visitCode` | دالة |
| `بيبوجس_يكست_هتمل_كومبيلير_فيسيت_كونديتيونال` | `pypugjs.ext.html.Compiler.visitConditional` | دالة |
| `بيبوجس_يكست_هتمل_كومبيلير_فيسيت_ميكسين` | `pypugjs.ext.html.Compiler.visitMixin` | دالة |
| `بيبوجس_يكست_هتمل_كومبيلير_فيسيت_يتش` | `pypugjs.ext.html.Compiler.visitEach` | دالة |
| `بيبوجس_يكست_هتمل_كومبيلير_فيسيت_يكستيندس` | `pypugjs.ext.html.Compiler.visitExtends` | دالة |
| `بيبوجس_يكست_هتمل_كومبيلير_ينتيربولات` | `pypugjs.ext.html.Compiler.interpolate` | دالة |
| `بيبوجس_يكست_هتمل_لوكال_كونتيكست_ماناجير` | `pypugjs.ext.html.local_context_manager` | دالة |
| `بيبوجس_يكست_ونديرسكور_بروسيس_بارام` | `pypugjs.ext.underscore.process_param` | دالة |
| `بيبوجس_يكست_ونديرسكور_كومبيلير` | `pypugjs.ext.underscore.Compiler` | دالة |
| `بيبوجس_يكست_ونديرسكور_كومبيلير_فيسيت_اتريبوتيس` | `pypugjs.ext.underscore.Compiler.visitAttributes` | دالة |
| `بيبوجس_يكست_ونديرسكور_كومبيلير_فيسيت_اسيجنمينت` | `pypugjs.ext.underscore.Compiler.visitAssignment` | دالة |
| `بيبوجس_يكست_ونديرسكور_كومبيلير_فيسيت_كود` | `pypugjs.ext.underscore.Compiler.visitCode` | دالة |
| `بيبوجس_يكست_ونديرسكور_كومبيلير_فيسيت_كونديتيونال` | `pypugjs.ext.underscore.Compiler.visitConditional` | دالة |
| `بيبوجس_يكست_ونديرسكور_كومبيلير_فيسيت_يتش` | `pypugjs.ext.underscore.Compiler.visitEach` | دالة |
| `بيبوجس_يكست_ونديرسكور_كومبيلير_ينتيربولات` | `pypugjs.ext.underscore.Compiler.interpolate` | دالة |
| `بيبوجس_يكسيبتيونس_كورينتلي_نوت_سوبورتيد` | `pypugjs.exceptions.CurrentlyNotSupported` | دالة |
| `بيبوجس_يكست_تورنادو_ATTRS_FUNC` | `pypugjs.ext.tornado.ATTRS_FUNC` | ثابت |
| `بيبوجس_يكست_تورنادو_ITER_FUNC` | `pypugjs.ext.tornado.ITER_FUNC` | ثابت |
| `بيبوجس_يكست_تورنادو_يسكاب_FUNC` | `pypugjs.ext.tornado.ESCAPE_FUNC` | ثابت |
| `بيبوجس_يكست_جينجا_ATTRS_FUNC` | `pypugjs.ext.jinja.ATTRS_FUNC` | ثابت |
| `بيبوجس_يكست_جينجا_ITER_FUNC` | `pypugjs.ext.jinja.ITER_FUNC` | ثابت |
| `بيبوجس_يكست_ماكو_ATTRS_FUNC` | `pypugjs.ext.mako.ATTRS_FUNC` | ثابت |
| `بيبوجس_يكست_ماكو_ITER_FUNC` | `pypugjs.ext.mako.ITER_FUNC` | ثابت |
