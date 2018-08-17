[C#]TCP通信 - 送信
====

このページではC#でのTCP通信(Server側)送信サンプルについて記載する。

# 画面レイアウト

<details>

<summary>レイアウトコード</summary>

```cs
namespace TcpServerTest
{
    partial class SendTestForm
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
            this.btn_send = new System.Windows.Forms.Button();
            this.tb_sendMessage = new System.Windows.Forms.TextBox();
            this.hostIpAddress = new System.Windows.Forms.Label();
            this.tableLayoutPanel1.SuspendLayout();
            this.SuspendLayout();
            // 
            // tableLayoutPanel1
            // 
            this.tableLayoutPanel1.ColumnCount = 2;
            this.tableLayoutPanel1.ColumnStyles.Add(new System.Windows.Forms.ColumnStyle(System.Windows.Forms.SizeType.Percent, 66.66666F));
            this.tableLayoutPanel1.ColumnStyles.Add(new System.Windows.Forms.ColumnStyle(System.Windows.Forms.SizeType.Percent, 33.33334F));
            this.tableLayoutPanel1.Controls.Add(this.btn_send, 1, 1);
            this.tableLayoutPanel1.Controls.Add(this.tb_sendMessage, 0, 1);
            this.tableLayoutPanel1.Controls.Add(this.hostIpAddress, 0, 0);
            this.tableLayoutPanel1.Dock = System.Windows.Forms.DockStyle.Fill;
            this.tableLayoutPanel1.Location = new System.Drawing.Point(0, 0);
            this.tableLayoutPanel1.Name = "tableLayoutPanel1";
            this.tableLayoutPanel1.RowCount = 2;
            this.tableLayoutPanel1.RowStyles.Add(new System.Windows.Forms.RowStyle(System.Windows.Forms.SizeType.Percent, 50F));
            this.tableLayoutPanel1.RowStyles.Add(new System.Windows.Forms.RowStyle(System.Windows.Forms.SizeType.Percent, 50F));
            this.tableLayoutPanel1.RowStyles.Add(new System.Windows.Forms.RowStyle(System.Windows.Forms.SizeType.Absolute, 20F));
            this.tableLayoutPanel1.Size = new System.Drawing.Size(410, 63);
            this.tableLayoutPanel1.TabIndex = 0;
            // 
            // btn_send
            // 
            this.btn_send.Dock = System.Windows.Forms.DockStyle.Fill;
            this.btn_send.Enabled = false;
            this.btn_send.Location = new System.Drawing.Point(276, 34);
            this.btn_send.Name = "btn_send";
            this.btn_send.Size = new System.Drawing.Size(131, 26);
            this.btn_send.TabIndex = 0;
            this.btn_send.Text = "Send";
            this.btn_send.UseVisualStyleBackColor = true;
            this.btn_send.Click += new System.EventHandler(this.btn_send_Click);
            // 
            // tb_sendMessage
            // 
            this.tb_sendMessage.Dock = System.Windows.Forms.DockStyle.Fill;
            this.tb_sendMessage.Enabled = false;
            this.tb_sendMessage.Location = new System.Drawing.Point(3, 34);
            this.tb_sendMessage.Name = "tb_sendMessage";
            this.tb_sendMessage.Size = new System.Drawing.Size(267, 19);
            this.tb_sendMessage.TabIndex = 1;
            // 
            // hostIpAddress
            // 
            this.hostIpAddress.Anchor = System.Windows.Forms.AnchorStyles.Left;
            this.hostIpAddress.AutoSize = true;
            this.tableLayoutPanel1.SetColumnSpan(this.hostIpAddress, 2);
            this.hostIpAddress.Location = new System.Drawing.Point(3, 9);
            this.hostIpAddress.Name = "hostIpAddress";
            this.hostIpAddress.Size = new System.Drawing.Size(192, 12);
            this.hostIpAddress.TabIndex = 2;
            this.hostIpAddress.Text = "IPAddress : ---.---.-.--- Port : ----";
            // 
            // SendTestForm
            // 
            this.AutoScaleDimensions = new System.Drawing.SizeF(6F, 12F);
            this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
            this.ClientSize = new System.Drawing.Size(410, 63);
            this.Controls.Add(this.tableLayoutPanel1);
            this.Name = "SendTestForm";
            this.Text = "SendTestForm";
            this.FormClosed += new System.Windows.Forms.FormClosedEventHandler(this.SendTestForm_FormClosed);
            this.tableLayoutPanel1.ResumeLayout(false);
            this.tableLayoutPanel1.PerformLayout();
            this.ResumeLayout(false);

        }

        #endregion

        private System.Windows.Forms.TableLayoutPanel tableLayoutPanel1;
        private System.Windows.Forms.Button btn_send;
        private System.Windows.Forms.TextBox tb_sendMessage;
        
        private System.Net.IPAddress m_ipAddress = null;
        private System.Net.Sockets.TcpClient m_tcpClient = null;
        private System.Windows.Forms.Label hostIpAddress;
    }
}
```

</details>

![画面](./img/TI_CS_TcpSend_image01.png)

# サンプルコード

```cs
using System;
using System.Net;
using System.Net.Sockets;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace TcpServerTest
{
    public partial class SendTestForm : Form
    {
        public SendTestForm()
        {
            InitializeComponent();

            // ホスト名取得
            string hostName = Dns.GetHostName();
            // ホスト名からIPアドレスを取得
            IPAddress[] addresses = Dns.GetHostAddresses(hostName);

            // portは固定
            int port = 8888;

            string checkAddress = string.Empty;
            foreach(IPAddress address in addresses)
            {
                checkAddress = address.ToString();

                // IPv4でlocalhostでないアドレスなら取得
                if(checkAddress.IndexOf('.') > 0 && !checkAddress.StartsWith("127.", StringComparison.CurrentCultureIgnoreCase))
                {
                    m_ipAddress = address;
                    break;
                }
            }

            // IPアドレス取得失敗
            if(null == m_ipAddress)
            {
                tb_sendMessage.Enabled = false;
                btn_send.Enabled = false;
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

                    Invoke((Action)(() =>
                    {
                        tb_sendMessage.Enabled = true;
                        btn_send.Enabled = true;
                    }));
                }
            });
            task.Start();
        }

        private void btn_send_Click(object sender, EventArgs e)
        {
            if(m_tcpClient.Connected)
            {
                // NetworkStream
                NetworkStream networkStream = m_tcpClient.GetStream();

                string message = tb_sendMessage.Text;

                if(null != message)
                {
                    byte[] sendBytes = Encoding.UTF8.GetBytes(message + '\n');
                    networkStream.Write(sendBytes, 0, sendBytes.Length);

                    tb_sendMessage.Text = "";
                }
            }
        }

        private void SendTestForm_FormClosed(object sender, FormClosedEventArgs e)
        {
            if(null != m_tcpClient)
            {
                m_tcpClient.Close();
            }
        }
    }
}
```

# 参考

* [TCPクライアント・サーバープログラムを作成する](https://dobon.net/vb/dotnet/internet/tcpclientserver.html)