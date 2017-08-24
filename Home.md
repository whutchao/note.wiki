Welcome to the note wiki!


// int类型的IP转换为字符串
static string convertIpToStr(UINT32 ip)
{
    struct in_addr ip_addr;
    ip_addr.s_addr = ip;
    char *ip_str = inet_ntoa(ip_addr);

    return string(ip_str);
}