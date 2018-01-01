

@RunWith(SpringJUnit4ClassRunner.class)
@SpringBootTest(classes = { AppConfig.class })
@EnableScheduling
public class SchedulerTest {

	@Autowired
	TransactionFileUploadService transactionUploadService;

	@Autowired
	SftpService sftpService;

	@Test
	@Scheduled(fixedRate = 300000)
	public void fileUpload() throws Exception {
		System.out.println("schedular call");
		System.out.println("Method executed at every 5 mintes. Current time is :: " + new Date());
		sftpService.downloadFilesFromServer();
		transactionUploadService.uploadFile();
	}
}