import java.io.BufferedInputStream;
import java.io.BufferedOutputStream;
import java.io.File;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.OutputStream;
import java.util.Vector;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;

import com.jcraft.jsch.Channel;
import com.jcraft.jsch.ChannelSftp;
import com.jcraft.jsch.JSch;
import com.jcraft.jsch.JSchException;
import com.jcraft.jsch.Session;
import com.jcraft.jsch.SftpException;

@Service
public class `SftpService `{

	@Value("${sftp_host}")
	private String sftphost;

	@Value("${sftp_user}")
	private String sftpuser;

	@Value("${sftp_password}")
	private String sftppassword;

	@Value("${download_location}")
	private String downloadLocation;

	public void downloadFilesFromServer() {
		String SFTPHOST = sftphost;
		int SFTPPORT = 22;
		String SFTPUSER = sftpuser;
		String SFTPPASS = sftppassword;
		String SFTPWORKINGDIR = "/";
		Session session = null;
		Channel channel = null;
		ChannelSftp channelSftp = null;
		try {
			JSch jsch = new JSch();
			session = jsch.getSession(SFTPUSER, SFTPHOST, SFTPPORT);
			session.setPassword(SFTPPASS);
			java.util.Properties config = new java.util.Properties();
			config.put("StrictHostKeyChecking", "no");
			config.put("PreferredAuthentications", "publickey,keyboard-interactive,password");
			session.setConfig(config);
			int timeOutMilliseconds = 120000;
			session.connect(timeOutMilliseconds);

			channel = session.openChannel("sftp");
			channel.connect();
			channelSftp = (ChannelSftp) channel;
			channelSftp.cd(SFTPWORKINGDIR);

			Vector<ChannelSftp.LsEntry> list = channelSftp.ls(".");

			for (ChannelSftp.LsEntry oListItem : list) {

				if (!oListItem.getAttrs().isDir()) {
					System.out.println(oListItem.getFilename());
					BufferedInputStream bis = new BufferedInputStream(channelSftp.get(oListItem.getFilename()));
					File newFile = new File(downloadLocation + oListItem.getFilename());
					OutputStream os = new FileOutputStream(newFile);
					BufferedOutputStream bos = new BufferedOutputStream(os);
					int readCount;
					byte[] buffer = new byte[1024];
					while ((readCount = bis.read(buffer)) > 0) {
						bos.write(buffer, 0, readCount);
					}
					bis.close();
					bos.close();
					//ChannelSftp sftp = (ChannelSftp) channel;
					// Delete remote file
					channelSftp.rm(oListItem.getFilename()); // Note for SFTP grabs from this remote host,

				}
			}

			channel.disconnect();
			session.disconnect();

		} catch (JSchException | SftpException | IOException ex) {
			ex.printStackTrace();
		}
	}

}
