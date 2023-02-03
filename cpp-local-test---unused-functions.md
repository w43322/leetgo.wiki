```go
func (c cpp) getVectorDecl(t string, n string, d int) string {
	res := "\t"
	res += c.getVectorTypeName(d, t)
	res += fmt.Sprintf(" %s(", n)
	for i := 1; i <= d; i++ {
		res += fmt.Sprintf("dim%dSiz", i)
		if i == d {
			break
		}
		res += fmt.Sprintf(", %s(", c.getVectorTypeName(d-i, t))
	}
	res += strings.Repeat(")", d)
	res += ";\n"
	return res
}

func (c cpp) generateForLoop(dimCnt int, body string) string {
	var res string
	for i := 1; i <= dimCnt; i++ {
		res += strings.Repeat("\t", i)
		res += fmt.Sprintf(
			"for (int dim%dIdx = 0; dim%dIdx < dim%dSiz; ++dim%dIdx) {\n",
			i, i, i, i,
		)
	}
	res += strings.Repeat("\t", dimCnt+1)
	res += fmt.Sprintf("%s;\n", body)
	for i := dimCnt; i >= 1; i-- {
		res += strings.Repeat("\t", i)
		res += "}\n"
	}
	return res
}

func (c cpp) getScannerFuncName(d int, t string) string {
	return fmt.Sprintf("&operator>>(istream &is, %s &v)", c.getVectorTypeName(d, t))
}

func (c cpp) getPrinterFuncName(d int, t string) string {
	return fmt.Sprintf("&operator<<(ostream &os, const %s &v)", c.getVectorTypeName(d, t))
}

func (c cpp) generateScanner(d int, t string) string {
	res := "{\n"

	res += fmt.Sprintf("L0: switch (is.peek()) {\n")
	res += fmt.Sprintf("\tcase '[': is.ignore(); goto L1;\n")
	res += fmt.Sprintf("\tdefault : is.ignore(); return is;\n\t}\n")

	for i := 1; i < d; i++ {
		res += fmt.Sprintf("L%d: switch (is.peek()) {\n", i)
		res += fmt.Sprintf("\tcase ']': is.ignore(); goto L%d;\n", i-1)
		res += fmt.Sprintf("\tcase ',': is.ignore(); goto L%d;\n", i)
		res += fmt.Sprintf("\tcase '[': v%s.emplace_back();\n"+
			"\t          is.ignore(); goto L%d;\n\t}\n",
			strings.Repeat(".back()", i-1),
			i+1,
		)
	}

	res += fmt.Sprintf("L%d: switch (is.peek()) {\n", d)
	res += fmt.Sprintf("\tcase ']': is.ignore(); goto L%d;\n", d-1)
	res += fmt.Sprintf("\tcase ',': is.ignore(); goto L%d;\n", d)
	res += fmt.Sprintf("\tdefault : %s\n"+
		"\t          v%s.emplace_back(x);\n"+
		"\t          goto L%d;\n\t}\n",
		c.getScanCodeForType(0, t, "x", "is"),
		strings.Repeat(".back()", d-1),
		d,
	)

	res += "}"
	return res
}

func (c cpp) generatePrinter(d int, t string) string {
	res := "{\n"

	for i := 1; i <= d; i++ {
		res += strings.Repeat("\t", i)
		res += "os << '[';\n"
		res += strings.Repeat("\t", i)
		if i == 1 {
			res += "auto &&slice1 = v;\n"
		} else {
			res += fmt.Sprintf(
				"auto &&slice%d = slice%d[slice%dIdx];\n",
				i, i-1, i-1,
			)
		}
		res += strings.Repeat("\t", i)
		res += fmt.Sprintf(
			"for (int slice%dIdx = 0, slice%dSiz = slice%d.size(); slice%dIdx < slice%dSiz; ++slice%dIdx) {\n",
			i, i, i, i, i, i,
		)
		res += strings.Repeat("\t", i+1)
		res += fmt.Sprintf("if (slice%dIdx > 0) { os << ','; }\n", i)
	}
	res += strings.Repeat("\t", d)
	res += fmt.Sprintf("\t%s\n", c.getPrintCodeForType(0, t, fmt.Sprintf("slice%d[slice%dIdx]", d, d), "os"))
	for i := d; i >= 1; i-- {
		res += strings.Repeat("\t", i)
		res += "}\n"
		res += strings.Repeat("\t", i)
		res += "os << ']';\n"
	}

	res += "\treturn os;\n}"
	return res
}
```