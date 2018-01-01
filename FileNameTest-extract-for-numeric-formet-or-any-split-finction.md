
@RunWith(SpringJUnit4ClassRunner.class)
@SpringBootTest(classes = { AppConfig.class })
@EnableScheduling
public class FileNameTest {

	@Test
	public String accountNumberFilter() {

		String input = "NRCM.ICIC.EDELWEIS01122017.000405007519.csv";
		String output = null;
		Pattern pattern = Pattern.compile("\\d[0-9]*");
		Matcher matcher = pattern.matcher(input);

		while (matcher.find() == true) {
			output = matcher.group(0);
		}
		System.out.println(output);
		return output;

	}
}

// int start = inputFileName.indexOf('.');
	// int end = inputFileName.lastIndexOf('.');
	//
	// String bankName = "";
	// String accountNumber = "";
	//
	// if (start >= 0) {
	// bankName = inputFileName.substring(0, start);
	// if (end > start)
	// accountNumber = inputFileName.substring(start + 1, end);
	// }
	//
	// System.out.println(bankName);
	// System.out.println(accountNumber);