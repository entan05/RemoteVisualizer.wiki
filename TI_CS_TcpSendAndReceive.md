[C#]TCP通信 - 送受信
====

このページではC#でのTCP通信(Server側)送信サンプルについて記載する。

# 画面レイアウト

<details>

<summary>レイアウトコード</summary>

```cs
namespace TcpServerTest
{
    partial class SendAndReceiveTestForm
    {
        /// <summary>
        /// Required designer variable.
        /// </summary>
        private System.ComponentModel.IContainer components = null;

        /// <summary>
        /// Clean up any resources being used.
        /// </summary>
        /// <param name="disposing">true if managed resources should be disposed; otherwise, false.</param>
        protected override void Dispose(bool disposing)
        {
            if (disposing && (components != null))
            {
                components.Dispose();
            }
            base.Dispose(disposing);
        }

        #region Windows Form Designer generated code

        /// <summary>
        /// Required method for Designer support - do not modify
        /// the contents of this method with the code editor.
        /// </summary>
        private void InitializeComponent()
        {
            this.tableLayoutPanel1 = new System.Windows.Forms.TableLayoutPanel();
            this.hostIpAddress = new System.Windows.Forms.Label();
            this.tb_receiveBox = new System.Windows.Forms.TextBox();
            this.tb_sendBox = new System.Windows.Forms.TextBox();
            this.btn_send = new System.Windows.Forms.Button();
            this.tableLayoutPanel1.SuspendLayout();
            this.SuspendLayout();
            // 
            // tableLayoutPanel1
            // 
            this.tableLayoutPanel1.ColumnCount = 2;
            this.tableLayoutPanel1.ColumnStyles.Add(new System.Windows.Forms.ColumnStyle(System.Windows.Forms.SizeType.Percent, 66.66666F));
            this.tableLayoutPanel1.ColumnStyles.Add(new System.Windows.Forms.ColumnStyle(System.Windows.Forms.SizeType.Percent, 33.33334F));
            this.tableLayoutPanel1.Controls.Add(this.hostIpAddress, 0, 0);
            this.tableLayoutPanel1.Controls.Add(this.tb_receiveBox, 0, 1);
            this.tableLayoutPanel1.Controls.Add(this.tb_sendBox, 0, 2);
            this.tableLayoutPanel1.Controls.Add(this.btn_send, 1, 2);
            this.tableLayoutPanel1.Dock = System.Windows.Forms.DockStyle.Fill;
            this.tableLayoutPanel1.Location = new System.Drawing.Point(0, 0);
            this.tableLayoutPanel1.Name = "tableLayoutPanel1";
            this.tableLayoutPanel1.RowCount = 3;
            this.tableLayoutPanel1.RowStyles.Add(new System.Windows.Forms.RowStyle(System.Windows.Forms.SizeType.Absolute, 30F));
            this.tableLayoutPanel1.RowStyles.Add(new System.Windows.Forms.RowStyle(System.Windows.Forms.SizeType.Percent, 100F));
            this.tableLayoutPanel1.RowStyles.Add(new System.Windows.Forms.RowStyle(System.Windows.Forms.SizeType.Absolute, 30F));
            this.tableLayoutPanel1.Size = new System.Drawing.Size(800, 423);
            this.tableLayoutPanel1.TabIndex = 0;
            // 
            // hostIpAddress
            // 
            this.hostIpAddress.Anchor = System.Windows.Forms.AnchorStyles.Left;
            this.hostIpAddress.AutoSize = true;
            this.tableLayoutPanel1.SetColumnSpan(this.hostIpAddress, 2);
            this.hostIpAddress.Location = new System.Drawing.Point(3, 9);
            this.hostIpAddress.Name = "hostIpAddress";
            this.hostIpAddress.Size = new System.Drawing.Size(192, 12);
            this.hostIpAddress.TabIndex = 0;
            this.hostIpAddress.Text = "IPAddress : ---.---.-.--- Port : ----";
            // 
            // tb_receiveBox
            // 
            this.tableLayoutPanel1.SetColumnSpan(this.tb_receiveBox, 2);
            this.tb_receiveBox.Dock = System.Windows.Forms.DockStyle.Fill;
            this.tb_receiveBox.Location = new System.Drawing.Point(3, 33);
            this.tb_receiveBox.Multiline = true;
            this.tb_receiveBox.Name = "tb_receiveBox";
            this.tb_receiveBox.ScrollBars = System.Windows.Forms.ScrollBars.Both;
            this.tb_receiveBox.Size = new System.Drawing.Size(794, 357);
            this.tb_receiveBox.TabIndex = 1;
            // 
            // tb_sendBox
            // 
            this.tb_sendBox.Dock = System.Windows.Forms.DockStyle.Fill;
            this.tb_sendBox.Location = new System.Drawing.Point(3, 396);
            this.tb_sendBox.Name = "tb_sendBox";
            this.tb_sendBox.Size = new System.Drawing.Size(527, 19);
            this.tb_sendBox.TabIndex = 2;
            // 
            // btn_send
            // 
            this.btn_send.Dock = System.Windows.Forms.DockStyle.Fill;
            this.btn_send.Location = new System.Drawing.Point(536, 396);
            this.btn_send.Name = "btn_send";
            this.btn_send.Size = new System.Drawing.Size(261, 24);
            this.btn_send.TabIndex = 3;
            this.btn_send.Text = "send";
            this.btn_send.UseVisualStyleBackColor = true;
            this.btn_send.Click += new System.EventHandler(this.btn_send_Click);
            // 
            // SendAndReceiveTestForm
            // 
            this.AutoScaleDimensions = new System.Drawing.SizeF(6F, 12F);
            this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
            this.ClientSize = new System.Drawing.Size(800, 423);
            this.Controls.Add(this.tableLayoutPanel1);
            this.Name = "SendAndReceiveTestForm";
            this.Text = "SendAndReceiveTestForm";
            this.FormClosed += new System.Windows.Forms.FormClosedEventHandler(this.SendAndReceiveTestForm_FormClosed);
            this.tableLayoutPanel1.ResumeLayout(false);
            this.tableLayoutPanel1.PerformLayout();
            this.ResumeLayout(false);

        }

        #endregion

        private System.Windows.Forms.TableLayoutPanel tableLayoutPanel1;
        private System.Windows.Forms.Label hostIpAddress;
        private System.Windows.Forms.TextBox tb_receiveBox;
        private System.Windows.Forms.TextBox tb_sendBox;
        private System.Windows.Forms.Button btn_send;

        private System.Net.IPAddress m_ipAddress = null;
        private System.Net.Sockets.TcpClient m_tcpClient = null;
        private bool m_isClosed = false;
    }
}
```

</details>

![画面](./img/TI_CS_TcpSendAndReceive_image01.png)

# サンプルコード

```cs
using System;
using System.IO;
using System.Net;
using System.Net.Sockets;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace TcpServerTest
{
    public partial class SendAndReceiveTestForm : Form
    {
        public SendAndReceiveTestForm()
        {
            InitializeComponent();

            // ホスト名取得
            string hostName = Dns.GetHostName();
            // ホスト名からIPアドレスを取得
            IPAddress[] addresses = Dns.GetHostAddresses(hostName);

            // portは固定
            int port = 8888;

            string checkAddress = string.Empty;
            foreach (IPAddress address in addresses)
            {
                checkAddress = address.ToString();

                // IPv4でlocalhostでないアドレスなら取得
                if (checkAddress.IndexOf('.') > 0 && !checkAddress.StartsWith("127.", StringComparison.CurrentCultureIgnoreCase))
                {
                    m_ipAddress = address;
                    break;
                }
            }

            // IPアドレス取得失敗
            if (null == m_ipAddress)
            {
                return;
            }
            // 取得成功
            else
            {
                hostIpAddress.Text = "IPAddress : " + m_ipAddress.ToString() + " Port : " + port.ToString();
            }

            Task task = new Task(() =>
            {
                // 接続待ちを開始
                TcpListener tcpListener = new TcpListener(m_ipAddress, port);
                tcpListener.Start(0);

                // 接続要求受け入れ
                m_tcpClient = tcpListener.AcceptTcpClient();

                if (m_tcpClient.Connected)
                {
                    tcpListener.Stop();

                    // 受信stream
                    NetworkStream networkStream = m_tcpClient.GetStream();
                    StreamReader streamReader = new StreamReader(networkStream, Encoding.UTF8);

                    // 受信処理
                    string str = string.Empty;
                    do
                    {
                        if (m_isClosed)
                        {
                            break;
                        }
                        str = streamReader.ReadLine();
                        if (null == str)
                        {
                            break;
                        }
                        Invoke((Action)(() =>
                        {
                            tb_receiveBox.Text += str + "\r\n";
                            tb_receiveBox.ScrollToCaret();
                        }));
                    } while (!str.Equals(""));
                }
            });
            task.Start();
        }

        private void SendAndReceiveTestForm_FormClosed(object sender, FormClosedEventArgs e)
        {
            if (null != m_tcpClient)
            {
                m_isClosed = true;
                m_tcpClient.Close();
            }
        }

        private void btn_send_Click(object sender, EventArgs e)
        {
            if (m_tcpClient.Connected)
            {
                // NetworkStream
                NetworkStream networkStream = m_tcpClient.GetStream();

                string message = tb_sendBox.Text;

                if (null != message)
                {
                    byte[] sendBytes = Encoding.UTF8.GetBytes(message + '\n');
                    networkStream.Write(sendBytes, 0, sendBytes.Length);

                    tb_sendBox.Text = "";
                }
            }
        }
    }
}
```